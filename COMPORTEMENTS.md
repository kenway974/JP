# Comportements attendus

Liste de référence pour le passage en architecture hexagonale. Chaque comportement aura au moins un test
dont le nom commence par son numéro (ex. `C07 surface absente = 50 m²`), et un commit qui le cite.

Légende de l'état actuel :
- **OK** : le code actuel le fait déjà, le test fige le comportement.
- **CORRIGÉ** : le code actuel fait autre chose ; le comportement décrit est la cible (à valider).
- **AJOUT** : absent de la liste de départ, proposé ici (à garder ou retirer).
- **DÉCISION n** : dépend d'une décision en attente (voir en bas).

Les tests des cas d'usage tournent avec des faux ports en mémoire (aucune base, aucun réseau),
une horloge fixe (`Clock`) et des identifiants prévisibles (`IdGenerator`).

---

## A. Estimation (domaine pur)

- **C01** Une estimation renvoie une fourchette min/max autour d'un prix central (moyenne du prix de base × produit des multiplicateurs), arrondie à 50 €. — OK
- **C02** La marge part de 24 %, chaque particularité cochée la réduit de 1,8 point, sans descendre sous 8 %. — OK
- **C03** Un multiplicateur désactivé par l'admin vaut 1 (sans effet sur le prix). — OK
- **C04** Un multiplicateur personnalisé par l'admin remplace la valeur par défaut. — OK
- **C05** Si les réglages (prix de base, multiplicateurs) sont indisponibles, on utilise les valeurs par défaut. — OK (aujourd'hui un `try/catch` autour de Prisma ; demain l'adaptateur `EstimationSettings` renvoie les défauts en cas d'échec, le domaine ne sait rien de la base)
- **C06** L'estimation détaille les facteurs (`breakdown` avec impact en % et sens), les facteurs qui tirent le prix vers le bas et vers le haut, et ajoute un facteur générique quand une des deux listes est vide. — AJOUT
- **C07** Un prix de base personnalisé par l'admin remplace le prix par défaut, mais garde le libellé par défaut du service. — AJOUT

## B. Création d'un lead (`createLead`)

- **C08** Un lead est créé avec un identifiant de suivi unique (fourni par `IdGenerator`), la fourchette estimée, le statut `ESTIMATE_VIEWED` et un événement `ESTIMATE_VIEWED`. La réponse contient `leadId`, `prospectId`, `estimateMin`, `estimateMax` (HTTP 201). — OK
- **C09** Surface absente → calcul avec 50 m² ; âge du bâtiment absent → calcul avec « 10-20 ans ». Les valeurs absentes restent absentes dans le lead enregistré. — OK (précision ajoutée)
- **C10** Prénom, téléphone, ville et e-mail sont nettoyés (espaces en début et fin). — OK (e-mail ajouté)
- **C11** Des données invalides sont refusées (HTTP 400) et rien n'est enregistré : service ou logement inconnu, surface hors 10–1000, prénom < 2 caractères, téléphone hors 8–20, ville < 2, e-mail mal formé. — OK
- **C12** Le lead est transmis au CRM et l'identifiant CRM est enregistré sur le lead. — DÉCISION 2 (aujourd'hui : lancé sans attendre)
- **C13** Si le CRM échoue (ou dépasse le délai), le lead existe quand même et la réponse est un succès. — OK / DÉCISION 2

## C. Suivi du lead (`requestCallback`, `trackLeadAction`)

- **C14** Une demande de rappel passe le lead en `CALLBACK_REQUESTED`, ajoute un événement `CALLBACK_REQUESTED` (créneau préféré et message en métadonnées) et notifie le CRM. — OK, voir contradiction n° 2
- **C15** Une demande de rappel pour un prospect inconnu répond OK sans rien faire. — OK sur le POST, mais le front utilise le PATCH qui répond 404 (contradiction n° 2)
- **C16** Une action autorisée change le statut : `CALLBACK_REQUESTED` → `CALLBACK_REQUESTED`, `APPOINTMENT_BOOKED` → `APPOINTMENT_BOOKED`, `CONTACT_FORM_SUBMITTED` → `CONTACTED`. Un événement du même type est ajouté et le CRM est notifié. — OK
- **C17** Une action autorisée sans effet sur le statut (ex. `PHONE_CLICKED`) est tracée (événement + CRM) sans changer le statut. — CORRIGÉ (voir contradiction n° 1)
- **C18** Une action hors de la liste autorisée est refusée (HTTP 400) et rien n'est enregistré. — CORRIGÉ / DÉCISION 3
- **C19** Un prospect introuvable donne une erreur 404 (PATCH). — OK
- **C20** `prospectId` ou `action` manquant donne une erreur 400. — OK

## D. Envoi de l'estimation par e-mail (`sendEstimateEmail`) — AJOUT

Ce flux (`app/api/email/route.ts`) n'était pas dans la liste, mais c'est lui qui crée l'événement `QUOTE_EMAIL_SENT` dont dépendent les relances.

- **C21** Envoyer l'estimation génère le PDF, l'envoie par e-mail, puis passe le lead en `QUOTE_SENT`, ajoute un événement `QUOTE_EMAIL_SENT` et met à jour le CRM. — OK
- **C22** Si le lead n'avait pas d'e-mail, l'adresse saisie est enregistrée sur le lead. — OK
- **C23** Si l'envoi de l'e-mail échoue, le statut et l'historique ne changent pas. — OK
- **C24** Un lead introuvable donne 404 ; un e-mail invalide donne 400. — OK

## E. Rendez-vous (`bookSlot`, `cancelBooking`, `confirmBooking`)

- **C25** Réserver un créneau disponible crée une réservation `PENDING` et rend le créneau indisponible. — OK
- **C26** Un créneau déjà pris ou inexistant est refusé (HTTP 409), y compris quand deux réservations arrivent en même temps. — CORRIGÉ (aujourd'hui : lecture puis écriture sans condition, double réservation possible en concurrence)
- **C27** Un rendez-vous sans lead existant crée un lead minimal ; si le créneau est pris, aucun lead n'est créé. — CORRIGÉ / DÉCISION 1
- **C28** Un rendez-vous avec un `prospectId` inconnu est refusé (HTTP 404). — CORRIGÉ (aujourd'hui : 500)
- **C29** Une réservation passe le lead en `APPOINTMENT_BOOKED`, ajoute un événement `APPOINTMENT_BOOKED` (créneau et réservation en métadonnées) et met le CRM à jour (événement + statut). — OK
- **C30** Annuler une réservation la passe en `CANCELLED` et libère le créneau ; annuler une réservation inconnue ne fait rien. — OK dans l'adaptateur, mais aucune route ne l'appelle (contradiction n° 4)
- **C31** Confirmer une réservation la passe en `CONFIRMED` et enregistre la date de confirmation (horloge injectée). — OK dans l'adaptateur, aucune route ne l'appelle
- **C32** La liste des créneaux renvoie les créneaux disponibles entre deux dates (par défaut : maintenant → +7 jours), triés par date. — AJOUT

## F. Règles de relance (domaine pur, reprises de `lib/follow-up-rules.test.ts`)

- **C33** Une estimation envoyée et restée sans suite est relancée (type « estimation ») après le délai estimation (3 jours par défaut), pas avant.
- **C34** Un devis formel (statut « Devis envoyé » posé par l'admin) est relancé (type « devis ») après le délai devis (7 jours par défaut), pas avant.
- **C35** Si un devis formel est plus récent que l'estimation, c'est la relance « devis » qui s'applique.
- **C36** Une relance d'un type donné n'est jamais renvoyée pour le même envoi ; une relance « estimation » n'empêche pas la relance « devis » qui suit.
- **C37** Pas de relance sans e-mail ou vers une adresse de démonstration (`example.com/.org/.net`, `.test`, `.invalid`, `.example`, `.localhost`).
- **C38** Pas de relance pour une demande plus ancienne que la limite (21 jours par défaut).
- **C39** Pas de relance si un rendez-vous est pris, si le statut n'est pas « Devis envoyé », ou s'il n'existe aucune preuve d'envoi.
- **C40** L'interrupteur général désactive toutes les relances.
- **C41** Une exécution relance au plus N leads (20 par défaut), les plus anciens d'abord.
- **C42** Configuration : valeurs par défaut, valeurs invalides ou < 1 ignorées. La lecture de l'environnement sort du domaine (composition root). — CORRIGÉ (aujourd'hui `loadFollowUpConfig` lit `process.env` par défaut)
- **C43** Relance manuelle : le type suit la situation du lead (devis formel → « devis », statut « Devis à relancer » → « devis », sinon « estimation »).

## G. Exécution des relances et récap quotidien

- **C44** Une relance n'est tracée (`FOLLOW_UP_SENT`) qu'après un envoi réussi ; en cas d'échec rien n'est tracé et elle sera retentée au passage suivant. — OK
- **C45** L'échec d'une relance n'empêche pas les suivantes ; le résultat liste les succès et les échecs avec leur motif. — OK
- **C46** Une relance « devis » sur un lead en `QUOTE_SENT` le passe en `QUOTE_FOLLOW_UP` et trace un `STATUS_CHANGED` automatique. — OK
- **C47** En mode aperçu (`dryRun`), les candidats sont listés et rien n'est envoyé. — AJOUT
- **C48** La relance manuelle est refusée si le lead est introuvable ou sans e-mail valide ; elle est tracée avec `manual: true`. — AJOUT
- **C49** Le récap n'est envoyé que s'il y a quelque chose à signaler, sauf envoi forcé. — OK
- **C50** Le récap contient : nouveaux leads des dernières 24 h, nombre de leads « à traiter » et « à compléter », visites à planifier, devis à relancer, relances envoyées. — AJOUT
- **C51** Le passage quotidien relance d'abord, puis envoie le récap qui mentionne les relances réussies (pas les échecs) ; il renvoie le décompte éligibles / envoyées / échouées. — OK
- **C52** La route du passage quotidien refuse sans `CRON_SECRET` configuré (503) ou avec un mauvais jeton (401). — AJOUT

## H. Back-office : statut et notes — AJOUT

- **C53** Changer le statut d'un lead depuis l'admin enregistre le nouveau statut et un événement `STATUS_CHANGED { from, to }` ; un statut identique ou invalide ne fait rien. — OK (action serveur de la fiche lead)
- **C54** Ajouter une note crée un événement `NOTE { text }` (espaces retirés, longueur plafonnée) ; une note vide est ignorée. — OK

## I. Règles d'architecture (vérifiées automatiquement)

- **C55** `lib/domain` n'importe rien hors de `lib/domain` (ni Prisma, Next, zod, nodemailer, pdfkit, date-fns, `process.env`).
- **C56** `lib/application` n'importe que `lib/domain` et `lib/ports`.
- **C57** Seuls `lib/adapters` et le composition root importent `@prisma/client`, `nodemailer`, `pdfkit` et les SDK/API des fournisseurs.
- **C58** `app/` n'importe ni Prisma ni les adaptateurs : uniquement le composition root et les cas d'usage. — DÉCISION 5
- **C59** `npm run verify` lance lint, types, tests et règles de dépendances, et échoue si l'un échoue ; la CI le lance sur chaque push et pull request.

---

## Décisions en attente

1. **Rendez-vous sans lead (C27)** — proposition : une seule opération atomique (réserver le créneau sous condition « encore disponible », créer le lead, créer la réservation), tout ou rien.
2. **Envoi au CRM (C12, C13)** — proposition : attendre l'appel avec un délai court (ex. 3 s) ; échec ou dépassement journalisés sans faire échouer la réponse.
3. **PATCH /api/leads (C17, C18)** — proposition : liste fermée `CALLBACK_REQUESTED`, `APPOINTMENT_BOOKED`, `CONTACT_FORM_SUBMITTED`, `PHONE_CLICKED` ; métadonnées limitées à des champs connus (`preferredTime`, `message`).
4. **Test runner** — garder `tsx --test`, en élargissant le motif aux sous-dossiers (`lib/**/*.test.ts`).
5. **Périmètre de `app/` (C58)** — 24 fichiers de `app/` importent Prisma, dont des lectures simples (blog, avis, réalisations, sitemap, newsletter, dashboard). Sans eux, la règle C58 ne peut pas être stricte. Options : (a) tout passer par des ports de lecture ; (b) règle stricte seulement pour `app/api/leads`, `app/api/booking`, `app/api/email`, `app/api/cron` et les pages admin leads/automatisations, le reste en exception listée et assumée.
6. **Réservation concurrente (C26)** — proposition : mise à jour conditionnelle du créneau (`available = true` dans la condition) dans la même transaction que la création.
7. **Un seul rendez-vous par lead** — `Booking.leadId` est unique en base : un lead qui annule puis reprend rendez-vous provoque une erreur 500. À garder (et répondre 409) ou à changer (migration) ?
