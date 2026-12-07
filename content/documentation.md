---
title: Documentation technique
description: Comment Déclic est construit. Cas d'utilisation, déploiement, modules, séquences, états, données, lancement local, tests et limites connues du code actuel.
tags: [declic, technique, uml]
auteur: "Pierre"
statut: version du 7 décembre 2026
---

Documentation technique de Déclic, le jeu présenté sur [[index|l'accueil]]. Les choix du jeu côté psychologie sont expliqués dans [[presentation|la présentation]]. Cette page décrit le **code actuel** du dépôt `2026-equipe-12` : branche de travail `feat/ux-ui-joueur`, commit `d3c2fbe` du 6 décembre 2026. Ce commit n'est pas encore poussé : la dernière version poussée, `0b7aeaa` (même jour), n'en diffère que par un correctif de l'interface du téléphone et un test de plus. La version qui tourne en production n'a pas été vérifiée.

Cible : **Cloudflare Workers + Durable Objects** (JavaScript, modules ES), pages en HTML, CSS et JavaScript sans framework. La seule dépendance de développement est `wrangler` 4.127.0 (Node ≥ 22 pour les tests). Le maître du jeu (MJ) est une IA appelée par `fetch`, sans SDK : DeepSeek (`deepseek-flash`) si sa clé est posée, sinon OpenAI (`gpt-5-nano`), sinon un **MJ de secours** déterministe, sans réseau. En production, le Worker s'appelle `potentiel-cache` et le site est protégé par un mot de passe.

> [!note] Page technique
> Cette page s'adresse à qui veut vérifier comment le jeu fonctionne. Elle cite les fichiers et les fonctions du dépôt ; chaque diagramme est suivi d'un court paragraphe qui le résume. Les captures du site viennent du mode démo, avec des personnages inventés. Aucun secret n'apparaît ici : seulement des noms de variables.

**Choix de départ : la logique du jeu est une machine à états pure.** `src/jeu.js` n'a ni réseau, ni horloge système, ni aléatoire non injecté. `appliquer(etat, evenement, maintenant, contexte)` renvoie le nouvel état et une liste d'**effets** décrits comme des données (minuteur, appel au MJ, nettoyage). Le Durable Object `Partie` les exécute : il applique l'événement, **enregistre l'état avant les effets**, lance les effets, puis envoie à chaque écran **sa** vue, filtrée par rôle (`vue(etat, role, joueurId)`). Le déroulé se teste donc sans serveur, et la confidentialité se vérifie dans les tests : dans les vues, le texte complet d'une réponse ne va qu'à son auteur ; seul l'extrait retenu comme idée du tour est envoyé aux autres, à l'écran commun et à tous les téléphones.

## 1. Cas d'utilisation

```mermaid
flowchart LR
    JG(["Jeune, partie en groupe"])
    JS(["Jeune, partie seul"])
    A(["Animateur ou psychologue"])
    E(["Écran commun"])
    MJ(["MJ IA ou MJ de secours"])
    AD(["Compte de l'espace pro, en local seulement"])
    subgraph Declic["Déclic"]
        UC1(["Rejoindre avec le QR code ou le code à 4 lettres"])
        UC2(["Créer son personnage avec ses mots"])
        UC3(["Garder ou refuser une compétence"])
        UC4(["Répondre en privé à « Et toi, que fais-tu ? »"])
        UC5(["Passer son tour"])
        UC6(["Demander un coup de pouce"])
        UC7(["Choisir son histoire"])
        UC8(["Remplir le questionnaire avant et après"])
        UC9(["Répondre au débrief"])
        UC10(["Ouvrir et imprimer sa fiche"])
        UC11(["Créer la partie et la régler"])
        UC12(["Faire avancer les étapes"])
        UC13(["Choisir une autre idée"])
        UC14(["Afficher situation, minuteur, compteur, idée du tour"])
        UC15(["Analyser le récit"])
        UC16(["Choisir l'idée du tour"])
        UC17(["Repérer une compétence privée"])
        UC18(["Classer la réponse dans une piste"])
        UC19(["Écrire la phrase de liaison"])
        UC20(["Gérer comptes, codes et résultats conservés"])
    end
    JG --- UC1 & UC2 & UC4 & UC8 & UC9 & UC10
    JS --- UC2 & UC4 & UC7 & UC8 & UC9 & UC10
    A --- UC11 & UC12 & UC13
    E --- UC14
    MJ --- UC15 & UC16 & UC17 & UC18 & UC19
    AD --- UC20
    UC2 -.->|"«include»"| UC15
    UC2 -.->|"«include»"| UC3
    UC4 -.->|"«include»"| UC17
    UC17 -.->|"«include»"| UC3
    UC5 -.->|"«extend» après un « je ne sais pas »"| UC4
    UC6 -.->|"«extend» solo, 2 au plus par épisode"| UC4
    UC18 -.->|"«extend» solo, ou groupe avec histoire vivante"| UC4
    UC13 -.->|"«extend»"| UC16
    UC19 -.->|"«extend» si une idée est retenue"| UC16
```

Le MJ propose : l'animateur peut « Choisir une autre idée », et le jeune garde ou refuse chaque compétence (« C'est moi » / « Pas moi », « Je la garde » / « Pas moi »). En solo, il n'y a ni écran commun ni idée du tour : chaque réponse écrite peut recevoir une compétence privée, et une réponse sérieuse fait avancer l'histoire d'une piste. Le compte de l'espace pro (psychologue, conseiller, animateur, administrateur) n'existe qu'en local : sans base D1, `/api/admin/*` répond 503 (section 6).

## 2. Déploiement et composants

### 2.1 Des navigateurs au Durable Object

```mermaid
flowchart LR
    subgraph Nav["Navigateurs"]
        E["Écran commun<br/>ecran.html + ecran.js"]
        T["Téléphone en groupe<br/>joueur.html + joueur.js"]
        S["Téléphone en solo<br/>/solo : joueur.js<br/>+ joueur-solo.js"]
        F["Fiche à imprimer<br/>fiche.html<br/>+ fiche-page.js"]
    end
    W["Worker potentiel-cache<br/>src/worker.js<br/>1. porte d'accès, src/acces.js<br/>2. router, en-têtes"]
    AS[("Static Assets<br/>public/ : pages, JS,<br/>CSS, data/*.json")]
    RL["Limiteurs de débit<br/>LIMITE_ACCES, LIMITE_SOLO,<br/>LIMITE_CODES, LIMITE_ADMIN"]
    DO["Durable Object Partie<br/>une instance par partie<br/>(schéma 2.2)"]
    MJM["src/analyse.js<br/>et chaîne IA<br/>(schéma 2.2)"]

    E & T & S -->|"HTTPS et<br/>WebSocket"| W
    F -->|"HTTPS"| W
    W --> AS
    W --> RL
    W -->|"getByName"| DO
    W -->|"POST<br/>/api/analyse"| MJM
```

Toutes les requêtes passent d'abord par la porte d'accès, pages statiques comprises. Le Worker sert ensuite les pages, applique les limites de débit et confie chaque partie à son Durable Object. La fiche à imprimer n'ouvre pas de WebSocket : elle lit la fiche JSON par une simple requête HTTPS.

### 2.2 Dans le Durable Object

```mermaid
flowchart LR
    DO["Durable Object Partie<br/>src/partie.js"]
    ST[("Stockage du DO, backend SQLite<br/>etat, activite, gardesIA,<br/>jetonSolo, nettoyage, aConserver")]
    WS["WebSocket Hibernation<br/>étiquettes ecran,<br/>joueur, solo"]
    AL["Alarme unique<br/>minuteur, garde IA, abandon,<br/>authentification solo,<br/>nouvel essai D1, nettoyage"]
    JEU["src/jeu.js<br/>machine à états pure"]
    MJM["src/mj.js + src/analyse.js<br/>tâches du MJ,<br/>contrôle des sorties"]
    subgraph IA["Chaîne IA, openai.js"]
        DS["DeepSeek deepseek-flash<br/>si DEEPSEEK_API_KEY"]
        OA["OpenAI gpt-5-nano<br/>si OPENAI_API_KEY"]
        MOCK["MJ de secours mjMock<br/>déterministe, sans réseau"]
    end
    CRON["Cron quotidien 03:17 UTC<br/>scheduled puis purger"]
    D1[("Base D1<br/>environnement dev seulement")]

    DO --> ST & WS & AL
    DO --> JEU
    DO --> MJM
    MJM -->|"configIA :<br/>DeepSeek"| DS
    MJM -.->|"configIA :<br/>sinon OpenAI"| OA
    MJM -.->|"aucune clé,<br/>erreur, sortie<br/>refusée"| MOCK
    CRON -.->|"rien sans<br/>base liée"| D1
    DO -.->|"conservation,<br/>inactive en<br/>production"| D1
```

`configIA` choisit un seul fournisseur, selon la clé présente : DeepSeek, sinon OpenAI. Une erreur de DeepSeek ne bascule pas sur OpenAI ; elle passe directement au MJ de secours. « Raconter sans jouer » (`POST /api/analyse`) appelle `analyser` depuis le Worker, sans passer par une partie (schéma 2.1). Le cron quotidien ne fait rien tant qu'aucune base n'est liée.

| Route | Rôle |
|---|---|
| `/acces` | porte d'accès : vérifie le mot de passe du site et pose le cookie `declic_acces` |
| `POST /api/parties` | crée une partie de groupe : code à 4 lettres et clé de l'écran (`cleEcran`) |
| `GET /api/parties/CODE/ws` | WebSocket de l'écran (avec `cleEcran`) ou d'un joueur |
| `GET /api/parties/CODE/fiche/ID` | fiche JSON d'un joueur |
| `GET /p/CODE` | lien du QR code vers la page du téléphone |
| `POST /api/solo` | crée une partie solo et renvoie `{ id, jeton }` une seule fois |
| `GET /solo` | page du téléphone en solo |
| `GET /api/solo/ID/ws` | WebSocket du solo ; le jeton passe dans le premier message, jamais dans l'URL |
| `GET /api/solo/ID/fiche` | fiche JSON du solo, jeton dans l'en-tête `X-Jeton` |
| `POST /api/analyse` | « Raconter sans jouer » : analyse d'un récit, sans partie |
| `GET /api/conservation`, `POST /api/mes-donnees/effacer`, `/api/admin/*`, `/admin` | conservation et espace pro ; les pages sont servies en production, mais sans base `/api/admin/*` répond 503 et l'effacement 404 |

- **Porte d'accès.** `run_worker_first: true` (`wrangler.jsonc`) : le Worker passe avant les pages statiques, sur toutes les adresses. La porte n'est active que si le secret `MOT_DE_PASSE_SITE` existe. Le mot de passe saisi est comparé côté serveur, par HMAC et en temps constant. Le cookie `declic_acces` (`HttpOnly`, `SameSite=Lax`, 30 jours, `Secure` en HTTPS) contient une empreinte HMAC-SHA256, jamais le mot de passe ; changer le mot de passe invalide tous les cookies. 10 essais par minute et par IP (`LIMITE_ACCES`). Sans cookie, l'API et les WebSocket reçoivent un 401, les pages un formulaire sans script.
- **Worker.** Les réponses de l'API, de `/p/`, `/solo`, `/admin` et de la porte d'accès portent `nosniff`, `no-referrer`, `X-Frame-Options: DENY`, COOP et Permissions-Policy (`avecSecurite`) ; les pages statiques reçoivent les mêmes en-têtes sauf COOP, par `public/_headers` ; les réponses d'ouverture des WebSocket n'en reçoivent pas. La page admin reçoit en plus une CSP stricte, `noindex` et `no-store`. Les codes de partie sont 4 lettres tirées parmi 20 consonnes avec `crypto.getRandomValues`.
- **Durable Object.** Une instance par partie. Le stockage utilise l'API clé-valeur (`ctx.storage.get/put/deleteAll`) sur le backend SQLite ; aucun appel SQL. Les WebSocket sont en mode Hibernation : le ping/pong est traité sans réveiller l'objet, et le rôle comme l'identité viennent de la connexion, jamais du message. L'écran doit présenter `cleEcran`, comparée en temps constant ; en solo, seule une authentification `{ t: "auth", jeton }` est acceptée, dans les 10 s. Sinon, fermeture avec le code 4003.
- **Limites par partie.** 2 écrans, 3 sockets par joueur, 14 sockets de joueurs ; seau à jetons de 10 messages, recharge de 5 par seconde, fermeture (code 4008) après 20 refus ; 8 000 caractères par message.
- **Alarme.** Une seule, programmée sur l'échéance la plus proche : minuteur, chien de garde IA (45 s), abandon (6 h en groupe, 24 h en solo), authentification solo (10 s), nouvel essai d'écriture D1 (60 s), nettoyage.

## 3. Modules

Les flèches pointillées indiquent qui importe qui, d'après les `import` en tête de fichier : toutes les dépendances entre modules locaux sont tracées. Les méthodes sont notées sans leurs paramètres. Pour rester lisibles, le serveur et le client sont découpés en plusieurs schémas ; un module présent dans plusieurs schémas n'est détaillé qu'une fois (« voir a », « voir b »…).

### 3.1 Serveur — `src/`, 15 modules, 7 913 lignes

**a. Worker et Durable Object**

```mermaid
classDiagram
    direction LR
    class worker {
        <<src/worker.js>>
        +fetch()
        +scheduled()
        -router()
        -creerPartie()
        -creerSolo()
        -analyseSolo()
        -avecSecurite()
    }
    class Partie {
        <<Durable Object>>
        +init()
        +initSolo()
        +fetch()
        +webSocketMessage()
        +alarm()
        +fiche()
        +ficheSolo()
        +supprimer()
        -traiter()
        -executer()
        -diffuser()
        -lancerIA()
        -calculerIA()
        -verifierGardes()
    }
    class donnees {
        <<src/donnees.js>>
        +rome
        +metiers
        +univers
        +problemes
    }
    class jeu {
        <<voir b>>
    }
    class fiche {
        <<voir b>>
    }
    class mj {
        <<voir b>>
    }
    class analyse {
        <<voir b>>
    }
    class openai {
        <<voir b>>
    }
    class texte {
        <<voir b>>
    }
    class conservation {
        <<voir c>>
    }

    worker ..> analyse
    worker ..> donnees
    worker ..> openai
    worker ..> jeu
    worker ..> Partie : getByName
    Partie ..> jeu
    Partie ..> fiche
    Partie ..> mj
    Partie ..> analyse
    Partie ..> donnees
    Partie ..> openai
    Partie ..> texte
    Partie ..> conservation
```

Le Worker reçoit les requêtes et confie chaque partie à son Durable Object, `Partie` (`src/partie.js`). `Partie` est une enveloppe mince : elle applique chaque événement avec `jeu.js`, enregistre l'état, exécute les effets (appels au MJ, alarme, écritures en base) et diffuse les vues. `donnees.js` charge les fichiers JSON de `public/data/`.

**b. Moteur du jeu et MJ**

```mermaid
classDiagram
    direction LR
    class jeu {
        <<src/jeu.js>>
        +creerEtat()
        +appliquer()
        +vue()
        +effetsIAEnAttente()
        +resumeHistoire()
        +episodesSolo()
        +melangerFisherYates()
    }
    class mj {
        <<src/mj.js>>
        +creerMJ()
        +mjMock()
        +phraseCompetence()
        +citationValide()
        +liaisonValide()
        +systemPour()
    }
    class MJ {
        <<objet de creerMJ>>
        +choisir()
        +attribuerPrivee()
        +orienter()
        +deduireUnivers()
        +lier()
    }
    class openai {
        <<src/openai.js>>
        +configIA()
        +creerClient()
        +appelerJSON()
    }
    class analyse {
        <<src/analyse.js>>
        +analyser()
        +reperer()
    }
    class texte {
        <<src/texte.js>>
        +refusReponse()
        +estSansReponse()
        +estRemplissage()
        +citationTrouvee()
        +transitionFixe()
    }
    class univers {
        <<src/univers.js>>
        +appliquerJauge()
        +varianteDe()
        +episodeEffectif()
        +pisteParMotsCles()
        +universParInterets()
    }
    class fiche {
        <<src/fiche.js>>
        +ficheJoueur()
    }
    class gse {
        <<public/js/gse.js>>
        +ITEMS_GSE
        +scoreGSE()
    }
    class codesCentre {
        <<voir c>>
    }

    mj ..> MJ : crée
    mj ..> openai
    mj ..> jeu
    mj ..> univers
    mj ..> texte
    analyse ..> openai
    analyse ..> texte
    jeu ..> texte
    jeu ..> univers
    jeu ..> gse
    jeu ..> codesCentre
    fiche ..> jeu
    univers ..> texte
```

`jeu.js` porte toute la logique, sans aucune entrée-sortie. `mj.js` fabrique l'objet `MJ`, le même pour l'IA et pour le MJ de secours (`mjMock`) ; `openai.js` fait les appels HTTP au fournisseur. `texte.js` et `univers.js` regroupent les règles sur les réponses (refus, remplissage, citations) et sur les histoires (jauges, variantes, pistes). `gse.js` vient de `public/js/` : il est partagé avec le client.

**c. Accès, espace pro et conservation**

```mermaid
classDiagram
    direction TB
    class worker {
        <<voir a>>
    }
    class acces {
        <<src/acces.js>>
        +accesActif()
        +accesAutorise()
        +traiterAcces()
        +refusAcces()
    }
    class admin {
        <<src/admin.js>>
        +routerAdmin()
        +traiterAdmin()
        +purger()
        +DROITS
    }
    class auth {
        <<src/auth.js>>
        +hacherMotDePasse()
        +verifierMotDePasse()
        +verifierTotp()
        +sessionValide()
        +csrfValide()
    }
    class conservation {
        <<src/conservation.js>>
        +conservationActive()
        +verifierCode()
        +resultatAConserver()
        +ecrireResultat()
        +effacerResultat()
    }
    class codes {
        <<src/codes.js>>
        +hmacCode()
        +tirerCodeCentre()
    }
    class codesCentre {
        <<public/js/codes-centre.js>>
        +analyserCode()
    }
    class donnees {
        <<voir a>>
    }

    worker ..> acces
    worker ..> conservation
    worker ..> admin
    admin ..> auth
    admin ..> codes
    admin ..> conservation
    admin ..> donnees
    conservation ..> codes
    codes ..> codesCentre
```

Le Worker importe la porte d'accès (`acces.js`), l'espace pro (`admin.js`) et la conservation. `admin.js` n'importe pas `worker.js` : il reçoit du Worker les fonctions dont il a besoin (`OUTILS_ADMIN`). `codes-centre.js`, comme `gse.js`, est partagé entre le client et le serveur.

- Dans `jeu.js`, une table de gestionnaires `H` associe chaque message (`rejoindre`, `recit`, `reponse`, `passer`, `garder_competence`…) à un rôle autorisé (`ecran` ou `joueur`) et à une fonction. Les messages réservés au solo (`SOLO_SEULEMENT`) sont refusés en groupe et inversement (`GROUPE_SEULEMENT`). Les événements internes (`INTERNES` : `minuteur_fini`, `analyse_faite`, `attribution_faite`, `competences_privees`, `orientation_faite`, `liaison_faite`, `univers_deduit`, `erreur_ia`…) sont refusés s'ils viennent d'un client.
- `Partie` traduit chaque effet en action. `minuteur` et `annuler_minuteur` ne font rien d'eux-mêmes : l'alarme suit `etat.minuteurFin`. `nettoyer` enregistre l'échéance d'effacement. `analyser_recit`, `choisir`, `attribuer`, `orienter` et `deduire_univers` deviennent un appel au MJ surveillé par le chien de garde ; `lier` est un appel facultatif, sans chien de garde. `verifier_code` vérifie un code du Centre et renvoie l'événement `code_verifie`. `conserver` et `effacer_resultat` sont des écritures en base, mises en file.
- `creerMJ` renvoie directement `mjMock` s'il n'y a pas de clé ou si `MJ_MODE` vaut `"mock"`. Le MJ de secours ne rédige pas de phrase de liaison : la transition fixe de l'épisode s'affiche.

### 3.2 Client — `public/js/`, 18 modules, 6 899 lignes

**a. Téléphone et écran commun**

```mermaid
classDiagram
    direction LR
    class joueur {
        <<joueur.js, téléphone>>
        -connecter()
        -recevoir()
        -envoyer()
        -afficher()
        -ecranPour()
        -ecranPourSolo()
        -ecranQuestionnaire()
        -ecranDebrief()
    }
    class joueurSolo {
        <<joueur-solo.js>>
        +rendreEcranSolo()
        +jaugesAffichees()
        +ecranDebutSolo()
    }
    class joueurOutils {
        <<joueur-outils.js>>
        +ecranSolo()
        +continuerQuandMeme()
        +ANNONCE_CADRE
        +ANNONCE_CADRE_SOLO
        +QUESTIONS_DEBRIEF
        +RELAIS_ADULTE
    }
    class joueurConservation {
        <<joueur-conservation.js>>
        +ecranConservation()
        +blocCeQuiEstGarde()
    }
    class ecran {
        <<ecran.js, écran commun>>
        +rendreScene()
        +commandesPour()
        +reglagesHtml()
        +jaugesHtml()
        -demarrerEcran()
    }
    class effets {
        <<effets.js>>
        +confettisHtml()
        +chapitreHtml()
        +vibrer()
    }
    class gse {
        <<gse.js>>
        +scoreGSE()
    }
    class codesCentre {
        <<codes-centre.js>>
        +analyserCode()
    }
    class fiche {
        <<voir b>>
    }
    class riasec {
        <<voir b>>
    }

    joueur ..> joueurSolo
    joueur ..> joueurOutils
    joueur ..> joueurConservation
    joueur ..> fiche
    joueur ..> riasec
    joueur ..> gse
    joueur ..> effets
    joueur ..> codesCentre
    joueurSolo ..> effets
    joueurSolo ..> riasec
    joueurSolo ..> fiche
    joueurSolo ..> joueurOutils
    joueurSolo ..> joueurConservation
    joueurConservation ..> riasec
    joueurConservation ..> codesCentre
    joueurOutils ..> codesCentre
    effets ..> riasec
    ecran ..> joueurOutils
    ecran ..> effets
```

Le client ne décide rien du déroulé de la partie : il affiche la vue reçue du serveur et envoie des messages. `joueur.js` sert la page du téléphone, en groupe comme en solo ; `joueur-solo.js` dessine les écrans propres au solo, et `ecranSolo` (`joueur-outils.js`) décide seulement quel écran montrer (cadre, questionnaire, création, choix de l'histoire, épisode, « Encore un épisode ? », débrief, fin). `ecran.js` sert l'écran commun.

**b. Fiche, « Raconter sans jouer » et espace pro**

```mermaid
classDiagram
    direction LR
    class fichePage {
        <<fiche-page.js>>
    }
    class fiche {
        <<fiche.js>>
        +rendreFiche()
        +normaliserFiche()
        +blocTonHistoire()
        +blocChampDesPossibles()
        +blocPlanAction()
    }
    class riasec {
        <<riasec.js>>
        +blocInteretsOrdonnes()
        +typeDe()
        +echapper()
    }
    class metiersProches {
        <<metiers-proches.js>>
        +metiersParZone()
    }
    class outil {
        <<outil.js>>
    }
    class exemples {
        <<exemples.js>>
    }
    class analyseClient {
        <<analyse-client.js>>
        +analyserRecit()
    }
    class adminFront {
        <<admin.js, espace pro>>
    }
    class adminOutils {
        <<admin-outils.js>>
    }
    class mesDonnees {
        <<mes-donnees.js>>
    }
    class joueurOutils {
        <<voir a>>
    }
    class codesCentre {
        <<voir a>>
    }

    fichePage ..> fiche
    fichePage ..> joueurOutils
    fiche ..> metiersProches
    fiche ..> riasec
    fiche ..> joueurOutils
    outil ..> exemples
    outil ..> fiche
    outil ..> riasec
    outil ..> analyseClient
    outil ..> joueurOutils
    adminFront ..> adminOutils
    adminFront ..> fiche
    adminFront ..> riasec
    adminOutils ..> riasec
    mesDonnees ..> codesCentre
```

La fiche, elle, est mise en forme dans le navigateur. `rendreFiche` part de la fiche JSON du serveur (`ficheJoueur`), qui ne contient que des données brutes ; le classement des types d'activités (`blocInteretsOrdonnes`) et les métiers à explorer (`metiersParZone`, données O*NET 31.0 et ESCO) sont calculés dans le navigateur, de façon déterministe et sans IA.

- `riasec.js` fournit aussi `echapper`, qui protège le texte inséré dans les pages ; c'est pourquoi tant de modules l'importent. `joueur-outils.js` ne fait que réexporter une fonction de `codes-centre.js`.
- Les noms `joueurSolo`, `joueurOutils`, `fichePage`, etc. sont ceux des fichiers, écrits sans tiret ; `adminFront` désigne `public/js/admin.js`, à ne pas confondre avec `src/admin.js`.

## 4. Séquences

### 4.1 Une partie de groupe

```mermaid
sequenceDiagram
    autonumber
    actor A as Animateur, écran commun
    actor J as Jeunes, téléphones
    participant W as Worker
    participant DO as Partie, Durable Object
    participant Jeu as jeu.js
    participant MJ as MJ IA ou de secours

    A->>W: POST /api/parties
    W->>DO: getByName(code).init(réglages)
    W-->>A: code et cleEcran
    A->>DO: WebSocket de l'écran, avec cleEcran
    J->>DO: WebSocket du joueur, puis rejoindre
    A->>DO: demarrer
    DO->>Jeu: appliquer(etat, evenement)
    Jeu-->>DO: nouvel état et effets
    Note over DO,Jeu: pour chaque message, état enregistré avant les effets, puis une vue par rôle
    J->>DO: recit
    DO->>MJ: analyser_recit
    MJ-->>DO: analyse_faite, 3 compétences au plus
    J->>DO: valider_depart
    loop un épisode par joueur, 3 à 6 par défaut
        J->>DO: lu
        DO-->>A: réflexion 30 s, puis discussion
        A->>DO: fin_minuteur ou suivant
        J->>DO: reponse ou passer
        DO-->>A: 2/4 ont répondu, jamais le texte
        DO->>MJ: choisir, réponses mélangées et étiquetées J1, J2
        MJ-->>DO: attribution_faite
        DO-->>A: idée du tour et compétence repérée
        DO->>MJ: attribuer, un appel par joueur, puis lier
        MJ-->>DO: competences_privees, liaison_faite
        DO-->>J: à chacun sa carte, en privé
        J->>DO: afficher_pseudo, garder_competence
    end
    A->>DO: suivant, vers le débrief puis la fin
    Note over DO: effet nettoyer, effacement 1 h après la fin
```

L'épisode passe au suivant tout seul (`episodeBoucle`) quand l'auteur de l'idée a dit s'il veut afficher son pseudo, que les compétences privées sont arrivées et que chacun a dit s'il garde la sienne. Sinon, l'animateur envoie `suivant`. L'idée du tour s'affiche dès que `attribution_faite` est appliquée, avant les compétences privées : le Durable Object diffuse les vues après chaque événement. Le jeu n'envoie à l'IA ni pseudo ni identifiant : en groupe, les réponses sont étiquetées « J1 », « J2 »… Le texte libre (récit, réponses) part tel quel, sans filtrage : un nom que le jeune écrirait y figurerait (la page de confidentialité du jeu conseille de ne pas en écrire). Les pseudos servent seulement à contrôler les sorties de l'IA.

### 4.2 Un appel au MJ, avec repli

```mermaid
sequenceDiagram
    participant Jeu as jeu.js
    participant DO as Partie
    participant MJ as creerMJ, mj.js
    participant API as appelerJSON, openai.js
    participant Mock as mjMock

    Jeu-->>DO: effet choisir
    DO->>DO: garde IA enregistrée, échéance dans 45 s
    DO->>MJ: lancerIA, calculerIA, puis choisir
    Note over MJ,API: sans clé d'API, creerMJ renvoie directement mjMock
    MJ->>API: fetch, json_schema strict, 25 s au plus
    alt sortie valide
        API-->>MJ: JSON
        MJ->>MJ: vérifie étiquette, rotation, code dans la liste fermée, citation exacte
        MJ-->>DO: idée du tour
    else erreur, délai dépassé ou sortie refusée
        MJ->>Mock: même tâche
        Mock-->>MJ: résultat déterministe
        MJ-->>DO: idée du tour du MJ de secours
    end
    DO->>Jeu: appliquer attribution_faite
    Note over Jeu: jeu.js revérifie rotation et citation, et refuse un résultat périmé
    opt appel perdu, garde IA échue
        DO->>DO: alarm, puis verifierGardes
        DO->>Mock: lancerIA avec secours
    end
    opt exception dans le Durable Object
        DO->>Jeu: erreur_ia, avec un repli propre à chaque tâche
    end
```

Le repli existe à trois niveaux : dans `creerMJ`, chaque tâche bascule sur le MJ de secours en cas d'erreur ou de sortie refusée ; dans le Durable Object, le chien de garde relance un appel perdu avec le MJ de secours ; enfin, `erreur_ia` applique un repli par tâche (idée du tour : pas d'idée retenue ; piste : `pisteParDefaut` ; univers : choix déterministe). L'animateur peut aussi relancer avec `suivant`, et le jeune en solo avec « Continuer quand même » après 25 s.

### 4.3 Une partie solo

```mermaid
sequenceDiagram
    autonumber
    actor Y as Jeune, téléphone
    participant W as Worker
    participant DO as Partie solo-uuid
    participant MJ as MJ IA ou de secours

    Y->>W: POST /api/solo
    W->>W: LIMITE_SOLO, 30 par minute et par IP
    W->>DO: init en mode solo, qui appelle initSolo, empreinte SHA-256 du jeton
    W-->>Y: id et jeton, une seule fois
    Y->>DO: WebSocket /api/solo/ID/ws
    Y->>DO: auth avec le jeton, dans les 10 s
    Y->>DO: commencer, puis recit
    DO->>MJ: analyser_recit
    Y->>DO: valider_depart
    Y->>DO: interets, étiquettes et texte facultatif
    opt un texte est écrit
        DO->>MJ: deduire_univers, liste fermée
        MJ-->>DO: univers_deduit, le texte est effacé de l'état
    end
    Y->>DO: choisir_univers
    loop 3 épisodes
        Y->>DO: lu
        opt le jeune bloque
            Y->>DO: relance, 2 au plus, textes fixes
        end
        Y->>DO: reponse ou passer
        DO->>MJ: attribuer et, si la réponse est sérieuse, orienter
        MJ-->>DO: competences_privees, orientation_faite
        DO-->>Y: suite de l'histoire, jauges en aperçu, carte
        Y->>DO: garder_competence, puis continuer
    end
    Y->>DO: encore_un_episode, oui ou non
    opt oui, un 4e épisode
        Y->>DO: lu
        Y->>DO: reponse ou passer
        DO->>MJ: attribuer et, si la réponse est sérieuse, orienter
        Y->>DO: garder_competence, puis continuer
    end
    Y->>DO: debrief, 3 réponses facultatives, puis continuer
    Y->>W: GET /api/solo/ID/fiche, en-tête X-Jeton
    W->>DO: ficheSolo(jeton)
    DO-->>Y: fiche JSON, affichée par rendreFiche
```

En solo, il n'y a ni minuteur ni avance automatique : `episodeBoucle` renvoie toujours `false`, et le jeune envoie `continuer` quand il a lu la suite. La question « Encore un épisode ? » vient après le 3ᵉ épisode ; après le 4ᵉ, la partie passe directement au débrief. Une réponse sérieuse est une réponse acceptée par `refusReponse` qui n'est pas du remplissage (`estRemplissage`) ; ce tri est fait par le serveur, jamais par l'IA. L'IA ne choisit qu'un identifiant de piste ; si elle répond « aucune », un identifiant hors liste ou une erreur, le serveur se replie sur les mots-clés (`pisteParMotsCles`), puis sur `pisteParDefaut`.

## 5. États

### 5.1 Phases d'une partie de groupe (`etat.phase`)

```mermaid
stateDiagram-v2
    [*] --> accueil : POST /api/parties
    accueil --> creation : demarrer, au moins 1 joueur
    creation --> presentation : tous ont validé, ou suivant
    presentation --> reflexion : tous ont lu, ou suivant
    presentation --> echange : idem, réflexion réglée à 0 s
    reflexion --> echange : minuteur_fini, ou suivant
    echange --> reponse : fin_minuteur, ou suivant
    reponse --> competences : tous ont répondu ou passé, ou suivant
    competences --> presentation : épisode suivant
    competences --> debrief : après le dernier épisode
    competences --> fin : après le dernier épisode, sans débrief
    debrief --> fin : suivant
    fin --> [*] : effet nettoyer
    note right of echange
        Minuteur à zéro : tempsEcoule passe à vrai,
        la phase ne change pas.
    end note
```

Une partie de groupe passe par 9 phases. Seul le minuteur de réflexion change la phase de lui-même ; le reste avance quand tous les joueurs ont agi, ou quand l'animateur envoie `suivant`.

### 5.2 Phases d'une partie solo

```mermaid
stateDiagram-v2
    [*] --> accueil : POST /api/solo
    accueil --> creation : commencer
    creation --> univers : valider_depart, ou continuer
    univers --> presentation : choisir_univers
    presentation --> reponse : lu
    reponse --> competences : reponse ou passer
    competences --> presentation : continuer, épisode suivant
    competences --> encore : continuer, après le 3e épisode
    encore --> presentation : encore_un_episode oui
    encore --> debrief : encore_un_episode non
    competences --> debrief : continuer, après le 4e épisode
    debrief --> fin : continuer
    fin --> [*] : effet nettoyer
    note right of competences
        continuer attend la compétence privée et la piste.
        Après 25 s, il relance le MJ de secours.
    end note
```

Les diagrammes 5.1 et 5.2 utilisent les 11 valeurs que le code affecte à `phase` dans `src/jeu.js`. Règles portées par ces transitions :

- **Seul le minuteur de réflexion fait avancer la partie.** À la fin de la discussion ou du temps de réponse, l'état passe à `tempsEcoule: true` sans changer de phase : c'est l'animateur qui lance la suite. Les autres passages se font quand tous les joueurs ont agi (validé, lu, répondu, tranché) ou quand l'animateur envoie `suivant`.
- **Un absent a une réponse vide.** Quand l'animateur passe, `finReponse` complète les réponses manquantes par une chaîne vide.
- **Personne ne perd ses propositions de départ.** Si l'animateur clôt la création, les propositions non validées deviennent des compétences « en attente », que le jeune garde ou refuse plus tard.
- **`univers` et `encore` n'existent qu'en solo** ; `reflexion` et `echange` n'existent qu'en groupe.

### 5.3 Effacement d'une partie

```mermaid
stateDiagram-v2
    state "Partie active" as active
    state "Nettoyage programmé" as programme
    state "Stockage effacé" as efface
    [*] --> active : init ou initSolo
    active --> programme : phase fin, effet nettoyer
    programme --> efface : alarm 1 h après la fin, supprimer
    active --> efface : 6 h sans activité en groupe, 24 h en solo
    efface --> [*]
```

L'effacement (`supprimer`) tente d'abord une dernière écriture en base des résultats en attente, si la conservation est active, puis ferme les sockets (code 4001) et appelle `deleteAlarm()` et `deleteAll()` : tout le stockage de la partie disparaît.

## 6. Données et conservation

| Donnée | Où | Durée | Qui la voit |
|---|---|---|---|
| Pseudo (20 caractères au plus) et avatar | état du Durable Object | jusqu'à l'effacement de la partie | l'écran commun (liste des joueurs ; avec l'idée du tour, seulement avec accord) ; jamais envoyé à l'IA |
| Récit de départ (10 à 1 000 caractères) | état | idem | le jeune ; le MJ IA (`analyser_recit`) ; la fiche ne montre que la citation d'une compétence gardée |
| Réponses écrites (500 caractères au plus) | état | idem | l'auteur ; le MJ IA, sans pseudo (« J1 », « J2 »…) ; l'écran commun et les téléphones ne montrent que l'extrait de l'idée du tour |
| Note privée (200 caractères, groupe) | état | idem | son auteur seulement : ni l'écran, ni le MJ |
| Compétences proposées et choix « garder / pas moi » | état ; fiche JSON | idem | le jeune ; la compétence de l'idée du tour s'affiche sur l'écran commun, le pseudo seulement avec accord ; la fiche montre les compétences gardées |
| Tours passés | état ; champ `passes` de la fiche JSON | idem | personne dans l'interface depuis le 6 décembre 2026 (la fiche JSON les contient encore) ; jamais le groupe |
| Avis Oui / Un peu / Non | état ; champ `preferences` | idem | la fiche montre seulement les « oui » et « un peu » |
| Débrief écrit | état ; champ `debrief` | idem | son auteur au moment de l'écrire ; plus imprimé sur la fiche depuis le 6 décembre 2026 |
| Réponses et scores du questionnaire (GSE), avant et après | `joueurs[id].gse` : les 10 réponses et le score de chaque passation, ou le refus ; champ `efficacite` de la fiche JSON : score, nombre de réponses, refus | idem | aucune page (section 10) ; jamais envoyé à l'IA |
| Texte des intérêts (solo, 300 caractères) | état | effacé dès que l'univers est déduit | le MJ IA (`deduire_univers`) |
| Récit de « Raconter sans jouer » (30 à 10 000 caractères) | aucun stockage | le temps de l'analyse | le MJ IA (`POST /api/analyse`) |
| Jeton solo | téléphone (`pc-solo`) ; serveur : empreinte SHA-256 (`jetonSolo`) | sur le téléphone jusqu'à « Effacer cette partie de l'appareil » | jamais dans une URL |
| Identifiant du joueur en groupe | téléphone (`pc-joueur-<code>`) ; aussi dans l'adresse de la WebSocket, du lien de la fiche et de `GET /api/parties/CODE/fiche/ID`, donc dans l'historique du navigateur et dans les journaux d'adresses de Cloudflare (observabilité activée) | stockage du navigateur ; utile tant que la partie existe | le téléphone ; derrière le mot de passe du site, quiconque a le lien de la fiche peut lire la fiche JSON (dont tours passés, débrief, score GSE) jusqu'à l'effacement de la partie |
| Cookie `declic_acces` | navigateur, `HttpOnly` | 30 jours | une empreinte, pas le mot de passe |
| Adresse IP | clé des limiteurs de débit par IP (`LIMITE_ACCES`, `LIMITE_SOLO`, `LIMITE_ADMIN`) | gérée par Cloudflare | Cloudflare ; jamais dans l'état de la partie ni dans la conservation |
| Voix dictée | service de reconnaissance du navigateur | non gardée par Déclic | le navigateur peut l'envoyer à son service de reconnaissance |
| Résultats conservés | base D1 | durée fixée par le Centre, purge quotidienne | **inactif en production** ; en local : psychologue ou conseiller selon la matrice `DROITS` |

L'état d'une partie est effacé **une heure après la fin**, ou après **6 h sans activité en groupe** et **24 h en solo**. Il n'y a pas de base de données en production : la liaison `DB` n'existe que dans l'environnement `dev` de `wrangler.jsonc`, avec un identifiant factice, et la CI déploie avec `--env=""`.

**Conservation (prête, inactive).** Le code contient un module complet : codes du Centre, âge, accord, consentement, espace pro `/admin`, page `mes-donnees.html`, purge quotidienne. Il ne s'allume qu'avec **trois verrous ouverts** (`conservationActive`) : `CONSERVATION` vaut exactement `"on"` (la valeur versionnée est `"off"`, à ne changer que sur décision écrite du Centre), la base `DB` est liée, et le réglage `conservation_active` vaut 1. Sinon, aucune requête D1. S'il était activé, il garderait, rattachés au code du Centre : les compétences gardées (code ROME, libellé, phrase du MJ, citation, marques « idée du tour » et « hors scénario »), les épisodes joués avec, pour chacun, le fait d'avoir passé son tour, le débrief écrit, l'univers, la date, et le consentement (tranche d'âge déclarée, accord parental requis, version du texte, date). Jamais le pseudo, le récit brut, les réponses brutes, le score GSE, l'IP ni le jeton. Les codes du Centre sont stockés sous forme de HMAC-SHA256 avec le secret `CODE_PEPPER`.

**Espace pro (local seulement).** Mots de passe en PBKDF2-SHA256 (100 000 itérations, 12 caractères au moins), TOTP obligatoire (RFC 6238, un code ne sert qu'une fois, secret chiffré en AES-GCM avec une clé dérivée de `CLE_TOTP`), sessions de 8 h au plus et 30 min d'inactivité, verrouillage 15 min après 5 échecs, CSRF par `Origin` et `X-CSRF`. Quatre rôles : `psychologue`, `conseiller`, `animateur`, `administrateur` ; d'après le code, « l'administrateur ne lit AUCUNE fiche ; l'animateur ne lit aucun résultat ».

## 7. Patterns

| Pattern | Où | Pourquoi |
|---|---|---|
| Machine à états pure, effets décrits comme des données | `appliquer` (`jeu.js`) ; `Partie.traiter`, `Partie.executer` | Tout le déroulé se teste sans serveur ; l'enveloppe autour du cœur pur reste mince. |
| Enregistrer avant d'agir | `Partie.traiter` | Un redémarrage de l'objet ne perd pas un état dont les effets sont déjà partis. |
| Événements internes réinjectés | `INTERNES` (`jeu.js`) ; `Partie.lancerIA` | Les résultats de l'IA et du minuteur repassent par `appliquer` comme un message ; un client ne peut pas les envoyer. |
| Repli en cascade | `configIA`, `creerMJ`, `Partie.lancerIA`, `/api/analyse` | Choix du fournisseur selon la clé présente (DeepSeek, sinon OpenAI), puis repli sur le MJ de secours en cas d'erreur, de délai dépassé ou de sortie refusée ; une erreur de DeepSeek ne bascule pas sur OpenAI. La partie continue sans IA. |
| Chien de garde à échéance enregistrée | `gardesIA`, `verifierGardes`, `alarm` | Un appel perdu est relancé avec le MJ de secours après 45 s, même après un redémarrage. |
| Validation des sorties de l'IA | `creerMJ` (liste fermée, rotation, `citationValide`), puis `jeu.js` | L'IA propose ; le serveur vérifie avant que le jeune ne voie quoi que ce soit. |
| Routeurs purs | `router` (`worker.js`), `routerAdmin` (`admin.js`) | Les routes se testent sans requête réelle. |
| Vues filtrées par rôle | `vue(etat, role, joueurId)` ; `Partie.diffuser` | Chacun ne reçoit que ce qu'il a le droit de voir. |
| Aléatoire injecté, à graine | `graineDe`, `aleaDepuis`, `melangerFisherYates` ; `etat.tirages` | Le mélange des réponses avant le MJ se rejoue et se vérifie. |
| Injection de dépendances | client IA injectable (`creerMJ`, `appelerJSON`) ; `OUTILS_ADMIN` | Tests sans réseau ; `admin.js` n'importe pas `worker.js`. |
| Contrôle d'accès par rôle | matrice `DROITS` (`admin.js`) | Les droits sont vérifiés côté serveur, pas seulement masqués dans la page. |
| Activation à trois verrous | `conservationActive` (`conservation.js`) | La conservation ne peut pas s'allumer par une seule erreur de configuration. |
| File d'écritures rejouée | `mettreEnFile`, `chaineD1`, alarme (`partie.js`) | Une écriture en base ratée est retentée toutes les 60 s. |
| Seau à jetons | `autoriser` (`partie.js`) | Limite les messages d'un client trop rapide, ferme la connexion en cas d'abus répété. |

## 8. Décisions et règles du jeu

### 8.1 Décisions D1 à D14 du mode solo et de l'espace pro

Ces décisions viennent du plan `PLAN-solo-admin.md` (1ᵉʳ décembre 2026). La colonne « Décision » dit aussi si le code actuel la respecte.

| # | Question | Où ça se joue | Décision |
|---|---|---|---|
| D1 | Comment nommer les conséquences d'une réponse et la tâche qui les choisit ? | `pistes`, `pisteParDefaut` (données des univers) ; tâche `orienter` | Des **pistes**, avec une piste par défaut ; la tâche du MJ s'appelle `orienter`. Respectée. |
| D2 | Que se passe-t-il après « Je passe », une réponse de remplissage ou une réponse sans piste ? | `finReponseSolo`, `orienterEpisode` (`jeu.js`) | Aucune piste, aucune jauge, aucun drapeau ; l'histoire continue. Respectée pour « Je passe » et le remplissage. Une réponse sérieuse qu'aucune piste ne reconnaît reçoit la `pisteParDefaut`, donc +1 sur une jauge, comme le prévoit la SPEC. |
| D3 | Combien de jauges, avec quelles règles ? | `JAUGES`, `appliquerJauge` (`univers.js`) ; `validerPiste` ; `jaugesAffichees`, `jaugesHtml` | 4 jauges fixes (`avancement`, `equipe`, `ressources`, `temps`), départ à 2, plafond à 5, **jamais de baisse**, +1 sur une seule jauge par piste, segments sans chiffre. Respectée. |
| D4 | Quel 4ᵉ épisode facultatif en solo ? | `episodesSolo`, `quatriemeEpisodeSolo`, phase `encore` | Toujours le dernier épisode de l'univers. Respectée dans les 4 univers. |
| D5 | Comment relancer un jeune qui bloque ? | `RELANCES_MAX`, `H.relance` ; `test/problemes.test.js` | 2 relances fixes au plus par épisode, rédigées à l'avance, 120 caractères au plus, terminées par « ? », sans mot-clé de l'épisode ni personne-ressource ; aucune n'est écrite par l'IA. Respectée, en solo seulement. |
| D6 | Qui écrit le résumé de l'histoire ? | `resumeHistoire` (`jeu.js`) ; `blocTonHistoire` (`fiche.js` client) | Assemblé sans IA à partir de phrases prévues (`resumeIntro`, puis le `resumeFin` de chaque piste jouée). L'option de réécriture par l'IA prévue au plan n'existe pas dans le code. |
| D7 | Comment choisir l'univers en solo ? | `H.interets`, `H.univers_deduit`, `H.choisir_univers` ; `universParInterets` ; tâche `deduireUnivers` | Étiquettes et texte facultatifs. Étiquettes seules : choix déterministe, sans IA. Avec un texte : `deduireUnivers` choisit dans la liste fermée des univers actifs, avec repli. Le texte est effacé de l'état dès le résultat. Respectée. |
| D8 | Que change le groupe dans cette version ? | `reglages` (`jeu.js`) ; `reglagesHtml` (`ecran.js`) | L'animateur choisit l'univers à l'accueil (le tournoi par défaut). Les jauges et pistes en groupe restent derrière la case « Histoire vivante (essai) », décochée par défaut. Respectée. |
| D9 | Quels univers pour 5 ou 6 joueurs ? | `maxJoueurs` (`jeu.js`) ; univers grisés dans `ecran.js` | Seul le tournoi du quartier (6 épisodes), par la règle « pas plus de joueurs que d'épisodes ». Respectée. |
| D10 | Comment identifier une partie solo ? | `creerSolo` (`worker.js`) ; `initSolo` (`partie.js`) | Durable Object `solo-<uuid>` ; jeton tiré à la création, renvoyé une fois ; seule son empreinte SHA-256 est stockée. Respectée. |
| D11 | Quand la conservation est-elle effective ? | `conservationActive` ; `wrangler.jsonc` | Seulement avec les trois verrous ouverts (section 6). Valeur versionnée `"off"`, base en local seulement : inactive en production. |
| D12 | Code du Centre et consentement : combien de messages ? | `H.code_centre`, `H.consentement` ; effet `conserver` | Deux messages distincts, un seul effet d'écriture. Il existe aussi `effacer_resultat` (retrait du consentement) et `verifier_code` (lecture). Respectée. |
| D13 | Comment se passe le débrief ? | `ecranDebrief` (`joueur.js`) ; `rendreEcranSolo` ; `H.debrief` ; `migrations/0001_init.sql` | Groupe : questions 1 et 2 à l'oral, la 3ᵉ écrite et facultative. Solo : 3 questions écrites et facultatives. Base : colonnes `debrief_q1` à `debrief_q3`. Respectée pour la saisie ; **écart** : les réponses ne sont plus imprimées sur la fiche depuis le 6 décembre 2026. |
| D14 | Le mot « solo » est-il réservé au nouveau mode ? | `public/index.html`, `outil.html` | Oui : l'outil sans jeu s'appelle « Raconter sans jouer ». Respectée. |

### 8.2 Règles du jeu dans le code

| Question | Où ça se joue | Décision |
|---|---|---|
| Combien de joueurs ? | `MAX_JOUEURS`, `maxJoueurs` (`jeu.js`) | de 1 à 6, jamais plus de joueurs que d'épisodes ; l'écran conseille 3 à 5 joueurs |
| Combien d'épisodes ? | `nbEpisodesParDefaut`, `tirerProblemes`, `TYPES_PAR_NB`, `histoire.parcours` | par défaut, un par joueur, entre 3 et 6 ; l'animateur peut en régler de 1 à 6, pas plus que l'univers n'en a (4 dans les univers de 4 épisodes). Dans le tournoi, qui n'a pas de parcours de groupe, les types suivent `TYPES_PAR_NB` : 1 épisode E ; 2 : E, A ; 3 : E, A, R ; 4 : E, A, I, C ; 5 : E, A, I, R, C ; 6 : les six. Dans les trois autres univers, les épisodes sont fixés par `histoire.parcours` : à 3 épisodes, scène E, R, S ; médiathèque A, I, C ; stand E, R, S |
| Quelles durées par défaut ? | `DUREE_REFLEXION_DEFAUT`, `dureeEchangeParDefaut`, `DUREE_REPONSE_DEFAUT` | réflexion 30 s, discussion max(90, 30 × nombre de joueurs) s, réponse 90 s ; aucun minuteur en solo |
| Qui fait avancer la partie ? | `H.suivant`, `episodeBoucle` | les joueurs quand tous ont agi, sinon l'animateur ; parmi les minuteurs, seule la réflexion avance seule |
| Combien de compétences de départ ? | `MAX_DEPART` | 3 au plus, aucun minimum ; récit de 10 à 1 000 caractères |
| Que faire d'un « je ne sais pas » ? | `refusReponse`, `estSansReponse`, `AMORCES` (`texte.js`) | refusé avec le code `sans_reponse` ; le téléphone propose trois débuts de phrase et « Je passe ce tour » |
| Comment l'idée du tour est-elle retenue ? | `H.attribution_faite`, `respecterRotation`, `competenceCitable` | rotation stricte entre joueurs ; citation exacte d'au moins 3 mots, ou la réponse entière ; l'animateur peut « Choisir une autre idée » |
| Qui reçoit une compétence privée ? | tâche `attribuerPrivee` | un appel par joueur, liste fermée ROME 4.0 de l'épisode, ou savoir-être marqué « hors scénario » ; « chacun a la même chance d'en recevoir une » |
| Le pseudo s'affiche-t-il avec l'idée ? | `H.afficher_pseudo` | seulement si l'auteur dit oui |
| Quand la partie est-elle effacée ? | `terminer`, `DELAI_NETTOYAGE_MS` ; `partie.js` | 1 h après la fin ; 6 h (groupe) ou 24 h (solo) sans activité |

## 9. Lancer, tester, déployer

**Lancer en local (Node ≥ 22).** D'après le README et `package.json` :

```bash
npm install
npm run dev          # wrangler dev, http://localhost:8787
```

- Sans clé d'IA, c'est le MJ de secours qui joue : le jeu reste entièrement jouable. On peut le forcer avec `npx wrangler dev --var MJ_MODE:mock`. Les clés (`DEEPSEEK_API_KEY` ou `OPENAI_API_KEY`) et, au besoin, `MOT_DE_PASSE_SITE` se mettent dans `.dev.vars`, copié depuis `.dev.vars.example` ; ce fichier n'est jamais commité.
- Partie seule : `/solo` ; « Raconter sans jouer » : `/outil.html`.
- Avec des téléphones : `npx wrangler dev --ip 0.0.0.0`, puis ouvrir l'écran par l'adresse IP du PC (un QR code vers `localhost` ne marche pas sur un téléphone). La dictée exige le https (`--local-protocol https`).
- Espace pro et conservation, en local seulement : `npm run db:migrate`, `npm run db:seed` (données factices), puis `npm run dev:db -- --var MJ_MODE:mock` et `/admin`.
- Autres commandes : `npm test`, `npm run check` (`wrangler deploy --dry-run`), et `npm run simulate -- http://127.0.0.1:8787` contre un `wrangler dev` lancé avec le MJ simulé.

**Tests.** `node --test "test/**/*.test.js"`, lancé sous Node v22.19.0 : **645 tests, 637 réussis, 8 sautés, 0 échec**, en 10,4 s environ.

| Fichier | Tests |
|---|---|
| `admin` | 26 |
| `conservation` | 29 |
| `cycle` | 17 |
| `ecran` | 17 |
| `front` | 82 |
| `integration` | 15 |
| `jeu` | 79 |
| `metiers` | 6 |
| `mj` | 55 |
| `problemes` | 263, dont les 8 sautés |
| `worker` | 56 |

- Les 8 tests sautés sont générés à partir des données (« variantes … # SKIP pas de variante ») pour 8 épisodes qui n'ont pas de variante.
- Les tests de base de données tournent sur un bouchon D1 fondé sur `node:sqlite` (`test/bouchon-d1.js`).
- Des tests imposent des règles du jeu, par exemple : exactement 2 relances par épisode, sans personne-ressource (`problemes.test.js`) ; aucun encart psy ni score d'auto-efficacité sur la fiche (`front.test.js`).
- `scripts/simulate.mjs` joue des parties complètes contre `wrangler dev`.

**CI/CD (`.github/workflows/ci-cd.yml`)**, sur `pull_request`, `push` vers `main` et à la demande :

1. **`tests`** : `npm ci`, `npm test`, puis `npm run check` (`wrangler deploy --dry-run`).
2. **`simulation`** : `wrangler dev` avec le MJ simulé ; une partie de groupe (écran et 3 joueurs en WebSocket) et une partie solo ; migrations D1 locales et données factices ; parties avec base liée mais conservation désactivée, en vérifiant que la base reste **inchangée** (empreinte avant et après) ; conservation activée en local (3 joueurs, 1 seul résultat en base) ; espace admin et purge déclenchée par `--test-scheduled` ; porte du mot de passe (401 sans cookie, 200 avec), avec une valeur de test.
3. **`deploiement`**, seulement sur `main` et si les secrets Cloudflare existent : `wrangler deploy --env=""`, recopie de `DEEPSEEK_API_KEY` et `MOT_DE_PASSE_SITE` dans les secrets du Worker, puis vérification que la production répond (12 essais espacés de 10 s, puis `POST /api/parties` et `POST /api/solo`).

`pages.yml` publie sur GitHub Pages ; il est sauté sur un dépôt privé.

**Historique.** 107 commits sur la branche de travail : le modèle de départ déposé par Code4Sud le 5 novembre, puis le travail de l'équipe du 18 novembre au 6 décembre 2026 ; 56 sur la branche `main` du dépôt de l'organisation Code4Sud, dont le dernier date du 20 novembre, fin du hackathon (la branche `feat/psycho-sources` de ce dépôt porte 6 commits de plus, des 21 et 22 novembre). Jalons : moteur pur, Worker et Durable Object, écran et téléphone pendant le hackathon (19 novembre) ; « Je passe ce tour », réflexion silencieuse et compétences privées (21-22 novembre) ; questionnaire d'auto-efficacité, univers et mode solo (1ᵉʳ-2 décembre) ; conservation et espace pro, porte d'accès (2 décembre) ; quatre univers actifs et interface du téléphone (4 décembre) ; fiche allégée (6 décembre).

## 10. Écarts et limites connus

**Le score du questionnaire d'auto-efficacité n'est affiché nulle part.** Le questionnaire est actif par défaut (réglage `efficacite`), en groupe comme en solo. Il se passe deux fois, « avant » et « après ». Pour chaque passation, `joueurs[id].gse` garde les 10 réponses (de 1 à 4, ou phrase passée) et le score, ou un refus (« Je préfère ne pas répondre »). `scoreGSE` fait la somme des 10 réponses (10 à 40) ; si 1 à 3 phrases sont passées, la moyenne × 10, arrondie ; au-delà, pas de score ; aucun seuil. La fiche JSON (champ `efficacite`) ne renvoie que le score, le nombre de réponses et le refus. Aucune vue ne contient le score, `rendreFiche` ne l'affiche pas et un test exige son absence de la fiche. Il est exclu de la conservation et disparaît avec la partie, une heure après la fin. En l'état, personne ne voit le score par l'interface ; il reste lisible dans la fiche JSON par qui a le lien de la fiche, tant que la partie existe (section 6). Le README prévoit pourtant de s'en servir pour évaluer un pilote : avec le code actuel, il n'est ni affiché ni conservé.

**Textes de l'interface périmés.** Le commit `cf601fc` du 6 décembre 2026 a retiré de la fiche la notice « Comment lire cette fiche », l'encart « Pour le psy ou le conseiller » (tours passés, score du questionnaire, débrief) et la « Question pour ton entretien ». Ces données sont toujours calculées et renvoyées par l'API, mais plus affichées. Plusieurs textes promettent encore cet affichage :

| Texte affiché | Où |
|---|---|
| Questionnaire : « seul le psy verra le résultat, sur ta fiche » ; en solo : « le résultat va seulement sur ta fiche à imprimer, pour le psy » | `public/js/joueur.js:845-846` |
| Réglage de l'animateur : « le score va seulement sur la fiche du psy » | `public/js/ecran.js:388` |
| Débrief : « ça ira sur ta fiche », « elle ira sur ta fiche », « elles vont sur ta fiche » | `public/js/ecran.js:703`, `public/js/joueur.js:914`, `public/js/joueur-solo.js:441` |
| Tour passé : « C'est juste noté sur ta fiche, pour en parler avec le psy si tu veux » | `public/js/joueur-outils.js:166`, `:310` |
| Fin du solo : « …avec ton histoire et un encart pour le psy » | `public/js/joueur-solo.js:473` |
| Description de la page de la fiche : « encart pour le psy » | `public/fiche.html:7` |
| Page « Données personnelles » : « Le psychologue ou le conseiller voit, sur la fiche imprimée, […] sa réponse au débrief, les épisodes où il a préféré passer son tour et, s'il l'a rempli, le score du questionnaire avant et après la partie » | `public/confidentialite.html:72` |

**Documents en retard sur le code.**
- `SPEC.md` (dernière modification le 4 décembre) et `README.md` décrivent encore l'encart psy, la notice et la question sur le vécu. La SPEC décrit aussi la décision solo dans une fenêtre modale ; depuis le 4 décembre, c'est un panneau dans la page.
- Âge du public : le README dit « à partir de 15 ans, sans âge maximum » ; la SPEC et les consignes du MJ disent « de 14 à 25 ans ».
- `confidentialite.html` ne cite qu'OpenAI (`gpt-5-nano`), alors que le code prend DeepSeek en priorité si sa clé existe ; elle dit le questionnaire présent « si l'animateur l'a activé », alors qu'il est actif par défaut, et décrit son score comme « la somme des réponses », sans le cas des phrases passées ; elle dit qu'une compétence repérée « s'affiche seulement sur son téléphone », ce qui est vrai pour les compétences privées mais pas pour celle de l'idée du tour, affichée sur l'écran commun. Sa liste des données enregistrées omet la note privée, le débrief, les avis et, en solo, le texte des intérêts ; elle ne cite ni le cookie `declic_acces` de 30 jours, ni les ressources externes chargées par les pages (Google Fonts, bandeau du hackathon, bibliothèque de QR code sur cdnjs), ni le module de conservation inactif.
- Commentaires de code périmés : `src/worker.js:2-3` dit que le Worker ne passe en premier que pour certaines adresses (contredit par `run_worker_first: true`) ; `src/mj.js:2` et `src/analyse.js:9` ne parlent que d'OpenAI. Les méthodes `evaluer` et `attribuer` de l'objet MJ, héritées de la version du hackathon, sont encore renvoyées par `creerMJ` et `mjMock`, mais plus rien ne les appelle : l'effet `attribuer` de `jeu.js` appelle `attribuerPrivee`.

**Ce qui ne fonctionne qu'en local.** La base D1, l'espace pro (la page `/admin` est servie en production, mais `/api/admin/*` y répond 503), la conservation des résultats et la page `mes-donnees.html` (servie, mais liée depuis aucune autre page ; son API répond 404 sans base). En production, le cron de purge tourne mais ne fait rien sans base liée. Les réglages de démonstration de l'espace pro (`DEMO: "on"`, `ADMIN_TOTP: "off"`) n'existent que dans l'environnement `dev`.

**Captures du site.** Les jauges de la capture du solo portent les libellés du mode démo (« La préparation », « L'équipe », « Les moyens », « La marge »). Dans l'univers du tournoi, ce sont « La préparation du tournoi », « L'ambiance dans l'équipe », « Budget et matériel » et « La marge avant le jour J ».

**Limites déclarées par le dépôt.**
- Les textes des 4 univers (pistes, conséquences, relances) doivent encore être relus par le psychologue ; l'histoire vivante en groupe reste désactivée en attendant cette relecture et un test en séance.
- Les durées (90 s, 30 s, discussion, débrief) sont des choix de conception, à vérifier au chronomètre.
- L'IA ne repère pas les révélations à risque (détresse, maltraitance) dans un récit ou une réponse : un protocole écrit reste à établir avec le Centre.
- Les mots de passe de l'espace pro utilisent 100 000 itérations PBKDF2, en dessous des 600 000 recommandées par l'OWASP ; le code le dit et compense par le TOTP obligatoire, le verrouillage et la limite par IP.
- Le fournisseur d'IA réellement actif en production dépend des secrets du Worker et n'a pas été vérifié pour cette page.
- L'effet du jeu sur le sentiment d'efficacité personnelle est une **hypothèse à tester**, pas un résultat : voir [[presentation|la présentation]].

---

Retour à [[index|l'accueil]] · [[presentation|La présentation]]
