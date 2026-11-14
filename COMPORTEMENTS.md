# Comportements attendus

Liste de référence pour le passage en architecture hexagonale et les évolutions décidées.
Chaque comportement aura au moins un test dont le nom commence par son numéro
(ex. `C07 surface obligatoire`), et un commit qui le cite.

Légende :
- **OK** : le code actuel le fait déjà, le test fige le comportement.
- **CORRIGÉ** : le code actuel fait autre chose ; ce qui est décrit est la cible.
- **NOUVEAU** : fonctionnalité décidée, absente aujourd'hui.
- **À VALIDER** : proposition de ma part sur un point que tu m'as laissé, ou question ouverte.

Deux niveaux de tests :
- **Cas d'usage** : faux ports en mémoire, horloge fixe (`Clock`), identifiants prévisibles (`IdGenerator`). Aucune base, aucun réseau.
- **Bout en bout** (Playwright) : l'application complète tourne dans un vrai navigateur, branchée sur les adaptateurs en mémoire via le composition root. Repérés `[E2E]`.

---

## A. Estimation (domaine pur)

- **C01** Une estimation renvoie une fourchette min/max autour d'un prix central (prix de base × multiplicateurs), arrondie à 50 €. — OK
- **C02** La marge dépend de la complétude des réponses facultatives : 25 % si aucune n'est renseignée, jusqu'à 5 % si toutes le sont (décroissance linéaire). Répondre « aucune particularité » compte comme une réponse. — CORRIGÉ (aujourd'hui : 24 % → 8 % selon le nombre de cases cochées)
- **C03** Un critère désactivé par l'admin n'a aucun effet sur le prix. — OK
- **C04** Un pourcentage personnalisé par l'admin remplace la valeur par défaut. — OK (le stockage passe d'un couple min/max à une seule valeur, voir C09)
- **C05** Si les réglages sont indisponibles, on utilise les valeurs par défaut. — OK
- **C06** L'estimation détaille les facteurs (impact en %, sens), ceux qui tirent le prix vers le bas et vers le haut, et un facteur générique quand une liste est vide. — OK
- **C07** Pour chaque réponse facultative manquante, l'estimation contient une mention : « Estimation à affiner : <information> n'a pas été précisé(e). » — NOUVEAU
- **C08** L'estimation renvoie un indice de précision (ex. « précision : 3/5 ») pour afficher au client que plus il répond, plus l'estimation est fine. — NOUVEAU

### Nouvelles questions du formulaire — À VALIDER

Proposition. Les pourcentages par défaut sont des hypothèses de départ, pas des données de marché : l'entreprise les ajuste dans le back-office (C09).

| Question | Pour quels services | Réponses et impact par défaut |
|---|---|---|
| Nombre de pièces concernées | tous | 1 : −10 % · 2-3 : 0 · 4-5 : +15 % · 6 et plus : +30 % (remplace la case « plusieurs pièces ») |
| Gamme souhaitée | tous sauf entretien | Économique : −10 % · Standard : 0 · Haut de gamme : +20 % |
| Isolation du logement | chauffage, climatisation | Bonne / rénovée : −5 % · Moyenne : 0 · Mauvaise / inconnue : +10 % |
| Énergie actuelle | chauffage | Gaz : 0 · Fioul : +10 % (dépose de cuve) · Électrique : +5 % · Bois : 0 · Aucune : voir « première installation » |
| Équipement souhaité | chauffage | Chaudière gaz : 0 · PAC air/eau : +40 % · PAC air/air : +10 % · Poêle : −15 % |
| Emplacement de l'unité extérieure | climatisation | Balcon / terrasse : 0 · Façade : +10 % · Toiture : +20 % |
| Type de VMC | VMC | Simple flux : 0 · Double flux : +60 % |
| Nature de l'intervention | plomberie, électricité | Réparation : −20 % · Remplacement : 0 · Création : +25 % |

## B. Réglages de l'estimation (back-office)

- **C09** L'admin voit chaque critère sous forme de pourcentage (« Maison individuelle : +12 % »), avec une seule valeur et un interrupteur actif/inactif ; les prix de base sont en euros. — CORRIGÉ (aujourd'hui : multiplicateurs bruts min/max)
- **C10** Pendant la saisie, un aperçu montre l'effet sur une estimation type. — NOUVEAU
- **C11** Une valeur hors limites est refusée avec un message clair : pourcentage entre −50 % et +200 %, prix min ≤ prix max, prix > 0. — NOUVEAU
- **C12** Seul un admin connecté peut lire ou modifier les réglages. — OK

## C. Création d'un lead

- **C13** Un lead est créé avec un identifiant de suivi unique, la fourchette, le statut « estimation vue » et un événement associé. — OK
- **C14** Champs obligatoires : service, type de logement, surface, urgence, prénom, téléphone, ville. Tout le reste est facultatif (âge du bâtiment, particularités, questions du tableau ci-dessus, e-mail). — CORRIGÉ (surface aujourd'hui facultative)
- **C15** La surface est acceptée de 1 à 1000 m². — CORRIGÉ (aujourd'hui 10 à 1000)
- **C16** Prénom, téléphone, ville et e-mail sont nettoyés (espaces en début et fin). — OK
- **C17** Des données invalides sont refusées (400) et rien n'est enregistré. — OK
- **C18** Le formulaire indique au client que les champs facultatifs non remplis rendent l'estimation moins précise. — NOUVEAU [E2E]
- **C19** Le lead est transmis au CRM et l'identifiant CRM est enregistré ; si le CRM échoue, le lead existe quand même, la réponse est un succès, et l'envoi passe dans la file d'attente (section H). — CORRIGÉ

## D. Actions du client sur son lead

- **C20** Une demande de rappel passe le lead en « rappel demandé », ajoute un événement (créneau préféré, message) et notifie le CRM. — OK
- **C21** Une demande de rappel avec un identifiant de suivi inconnu ou absent crée un lead « rappel demandé » avec le prénom et le téléphone saisis. — CORRIGÉ, À VALIDER (aujourd'hui : message d'erreur, demande perdue)
- **C22** Seules les actions suivantes sont acceptées : rappel demandé, clic sur le téléphone, signal d'intérêt (section F). Toute autre action est refusée (400) et rien n'est enregistré ; seules les informations prévues (créneau préféré, message) sont conservées. — CORRIGÉ, À VALIDER
- **C23** Un identifiant de suivi qui ne correspond à aucun lead est refusé (404), sauf pour la demande de rappel (C21). — OK
- **C24** Le formulaire de contact enregistre la demande, avertit l'entreprise par e-mail et la fait apparaître dans le back-office. — CORRIGÉ (aujourd'hui toujours refusé), À VALIDER (voir question 2)

## E. Envoi de l'estimation par e-mail

- **C25** Le bouton « Recevoir mon estimation par e-mail » est visible sans défiler, juste sous la fourchette, sur téléphone (390×844) et sur ordinateur (1280×800). — NOUVEAU [E2E]
- **C26** Envoyer l'estimation génère le PDF, l'envoie, puis passe le lead en « estimation envoyée », ajoute un événement et met le CRM à jour. — OK
- **C27** Si le lead n'avait pas d'e-mail, l'adresse saisie est enregistrée. — OK
- **C28** Si l'envoi échoue, le client voit un message rassurant (« vous la recevrez sous peu »), l'envoi passe dans la file d'attente, et le statut ne change qu'une fois l'e-mail réellement parti. — CORRIGÉ
- **C29** L'ouverture de l'e-mail est enregistrée (pixel de suivi) une seule fois par e-mail. — CORRIGÉ (aujourd'hui : le pixel pointe vers une adresse inexistante)
- **C30** Lead introuvable : 404. E-mail invalide : 400. — OK

## F. Rendez-vous

Deux types de rendez-vous :
- **Visite technique** : proposée par l'entreprise, quand il y a une estimation mais pas encore de devis formel.
- **Intervention** : demandée par le client, seulement s'il a reçu un devis formel.

### Visite technique (à l'initiative de l'entreprise)
- **C31** Depuis la fiche d'un lead, l'admin propose un ou plusieurs créneaux de visite ; le client reçoit un e-mail avec un lien pour choisir. — NOUVEAU, À VALIDER
- **C32** Le client choisit un des créneaux proposés : la visite est réservée et confirmée, les autres créneaux proposés sont libérés, le lead passe en « rendez-vous pris », le CRM est mis à jour. — NOUVEAU
- **C33** Un créneau qui n'a pas été proposé à ce lead ne peut pas être choisi par ce lien. — NOUVEAU

### Intervention (à l'initiative du client)
- **C34** Un client qui a reçu un devis formel peut demander un créneau d'intervention : la réservation est créée « en attente », le créneau devient indisponible, l'entreprise est avertie. — NOUVEAU
- **C35** L'admin confirme la demande d'intervention : la réservation passe « confirmée », la date de confirmation est enregistrée, le client est prévenu par e-mail. — NOUVEAU (l'adaptateur sait déjà confirmer, aucune route ne l'appelle)
- **C36** Un client sans devis formel ne peut pas réserver d'intervention. S'il n'a pas d'estimation, on l'invite à en faire une. S'il en a une, on lui propose d'envoyer un **signal d'intérêt**. — NOUVEAU [E2E]
- **C37** Le signal d'intérêt avertit l'entreprise par e-mail et le met en avant dans le back-office (lead marqué « très intéressé »). — NOUVEAU
- **C38** Le signal d'intérêt est limité à un par jour et trois au total par lead ; au-delà, le client voit un message et rien n'est envoyé. — NOUVEAU

### Règles communes
- **C39** Un créneau déjà pris ou inexistant est refusé (409), y compris quand deux réservations arrivent en même temps. — CORRIGÉ
- **C40** Un lead peut avoir au plus un rendez-vous actif (en attente ou confirmé) par type ; une deuxième demande est refusée (409). Un rendez-vous annulé n'empêche pas d'en reprendre un. — CORRIGÉ (aujourd'hui : un seul rendez-vous à vie par lead, deuxième demande = 500), À VALIDER (voir question 3)
- **C41** Un rendez-vous ne peut être pris que par un lead existant (lien avec identifiant de suivi) ; plus de création de lead « fantôme » au moment de la réservation. — CORRIGÉ
- **C42** Le client reçoit un rappel lui demandant de confirmer sa présence, envoyé lors du passage quotidien précédant le rendez-vous (au moins 24 h avant) ; il confirme d'un clic, et la confirmation apparaît dans le back-office. — NOUVEAU
- **C43** L'admin ou le client peut annuler un rendez-vous en donnant un motif obligatoire ; le créneau est libéré, l'autre partie est prévenue par e-mail, le motif est tracé dans l'historique. — NOUVEAU
- **C44** Annuler un rendez-vous déjà annulé ou inexistant ne fait rien. — OK
- **C45** La liste des créneaux renvoie les créneaux disponibles entre deux dates (par défaut maintenant → +7 jours), triés par date. — OK

## G. Relances (règles du domaine)

Reprises de `lib/follow-up-rules.test.ts`, plus la dernière relance.

- **C46** Une estimation restée sans suite est relancée après 3 jours, pas avant.
- **C47** Un devis formel est relancé après 7 jours, pas avant.
- **C48** Un devis formel plus récent que l'estimation fait appliquer la relance « devis ».
- **C49** Une relance n'est jamais renvoyée pour le même envoi ; une relance « estimation » n'empêche pas la relance « devis » qui suit.
- **C50** Pas de relance sans e-mail ou vers une adresse de démonstration.
- **C51** Pas de relance si un rendez-vous est actif, si le statut ne s'y prête pas ou sans preuve d'envoi.
- **C52** Interrupteur général.
- **C53** Au plus 20 relances par passage, les plus anciennes d'abord.
- **C54** Configuration : valeurs par défaut, valeurs invalides ignorées ; la lecture de l'environnement se fait dans le composition root. — CORRIGÉ
- **C55** Relance manuelle : le type suit la situation du lead.
- **C56** **Dernière relance** : un lead toujours sans réponse 21 jours après sa création (« estimation envoyée » ou « devis à relancer », aucun rendez-vous, aucun signal d'intérêt) reçoit une seule dernière relance, envoyée entre le 21e et le 28e jour ; ensuite plus rien. — NOUVEAU
- **C57** Contenu de la dernière relance (bonnes pratiques de l'e-mail de « clôture ») : court, sans pression, annonce que c'est le dernier message, rappelle la fourchette, propose deux boutons « Toujours intéressé » (= signal d'intérêt) et « Projet abandonné ». — NOUVEAU, À VALIDER
- **C58** Un clic sur « Projet abandonné » passe le lead en « perdu » avec le motif « abandon client » et arrête toute relance. — NOUVEAU, À VALIDER

## H. File d'attente des envois (e-mails et CRM)

- **C59** Tout e-mail ou appel au CRM qui échoue est placé en file d'attente avec le motif de l'échec. — NOUVEAU
- **C60** À chaque passage quotidien, les envois en attente sont retentés avant les relances. — NOUVEAU
- **C61** Un envoi est retenté au maximum 5 fois au total ; après le 5e échec il est marqué « abandonné ». — NOUVEAU
- **C62** Les envois abandonnés apparaissent en alerte dans le back-office et dans le récap quotidien. — NOUVEAU
- **C63** Un envoi qui réussit à une nouvelle tentative produit le même effet qu'un envoi réussi du premier coup (événement, changement de statut), une seule fois. — NOUVEAU
- **C64** Une relance qui échoue suit le même circuit ; elle n'est tracée comme envoyée qu'après succès. — CORRIGÉ (aujourd'hui retentée seulement si elle est encore sélectionnée par les règles)

## I. Exécution des relances et récap quotidien

- **C65** L'échec d'une relance n'empêche pas les suivantes ; le résultat liste succès et échecs. — OK
- **C66** Une relance de devis fait passer le lead à « devis à relancer » et trace le changement de statut. — OK
- **C67** En mode aperçu, les candidats sont listés et rien n'est envoyé. — OK
- **C68** La relance manuelle est refusée si le lead est introuvable ou sans e-mail valide ; elle est tracée comme manuelle. — OK
- **C69** Le récap n'est envoyé que s'il y a quelque chose à signaler, sauf envoi forcé. — OK
- **C70** Le récap contient : nouveaux leads (24 h), nombre « à traiter » et « à compléter », visites à planifier, devis à relancer, relances envoyées, signaux d'intérêt, rendez-vous en attente de confirmation, annulations, envois abandonnés. — CORRIGÉ (ajouts)
- **C71** Ordre du passage quotidien : file d'attente, rappels de rendez-vous, relances, puis récap qui mentionne tout cela. — CORRIGÉ
- **C72** La route du passage quotidien refuse sans secret configuré (503) ou avec un mauvais jeton (401). — OK

## J. Back-office

- **C73** Changer le statut d'un lead enregistre le statut et un événement « ancien → nouveau » ; un statut identique ou invalide ne fait rien. — OK
- **C74** Ajouter une note crée un événement « note » ; texte nettoyé et plafonné ; note vide ignorée. — OK
- **C75** Toutes les pages et routes du back-office exigent une session admin. — OK

## K. Pages publiques

- **C76** Blog, avis, réalisations, newsletter, page d'accueil et sitemap lisent leurs données via des cas d'usage et des ports, jamais directement Prisma. — CORRIGÉ
- **C77** Un article de blog ou une page inexistante donne une 404. — OK (à confirmer au moment du test)

## L. Règles d'architecture (vérifiées automatiquement)

- **C78** `lib/domain` n'importe rien hors de `lib/domain` (ni Prisma, Next, zod, nodemailer, pdfkit, date-fns, `process.env`).
- **C79** `lib/application` n'importe que `lib/domain` et `lib/ports`.
- **C80** Seuls `lib/adapters` et le composition root importent `@prisma/client`, `nodemailer`, `pdfkit` et les API des fournisseurs.
- **C81** Aucun fichier de `app/`, `components/` ou `middleware.ts` n'importe Prisma ni un adaptateur : uniquement le composition root et les cas d'usage.
- **C82** `npm run verify` lance lint, types, tests unitaires, tests de bout en bout et règles de dépendances, et échoue si l'un échoue ; la CI GitHub le lance à chaque push et pull request.

---

## Décisions prises

1. Rendez-vous : deux types (visite proposée par l'entreprise, intervention demandée par le client après devis formel) ; signal d'intérêt sinon.
2. Envois en échec : file d'attente, 5 tentatives, au rythme du passage quotidien (forfait gratuit Vercel : une fois par jour en semaine).
3. Actions client : liste fermée (C22).
4. Tests : `tsx --test` pour les cas d'usage, Playwright pour l'application complète sur adaptateurs en mémoire.
5. Toute page qui lit des données passe par l'architecture hexagonale.
6. Réservation concurrente : écriture conditionnelle « créneau encore libre ».
7. Formulaire de contact et pixel de suivi réparés dans ce chantier.

## Questions ouvertes

1. **Devis formel** : aujourd'hui il est fait hors de l'application, l'admin passe juste le statut à « devis envoyé ». Est-ce que ce statut suffit pour autoriser l'intervention, ou veux-tu pouvoir déposer le PDF du devis dans le back-office ?
2. **Formulaire de contact** : une demande de contact devient-elle un lead (avec service et logement facultatifs, ce qui demande une modification de la base), ou un simple message séparé des leads ?
3. **C40** : tu avais validé « un seul rendez-vous par lead », mais avec une visite puis une intervention, un même lead aura deux rendez-vous. Je propose un rendez-vous actif par type. D'accord ?
4. **C21, C31, C57, C58** et le tableau des nouvelles questions : propositions à valider.
