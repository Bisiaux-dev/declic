---
title: "Déclic"
auteur: "Pierre"
statut: "prototype"
---

Un jeu de rôle en ligne, conçu pour le Centre des Possibles, qui aide des jeunes à repérer leurs compétences avec leurs propres mots.

<div class="acces">

- **[Jouer à Déclic](https://potentiel-cache.planbhunalp.workers.dev)**<br/>Le jeu en ligne. L'accès est protégé par un mot de passe, que Pierre communique séparément.
- **[[presentation|Présentation du projet]]**<br/>Les choix du jeu et leurs sources en psychologie (Bandura, auto-efficacité), et les questions qui restent ouvertes.
- **[[documentation|Documentation technique]]**<br/>Architecture, diagrammes UML, décisions de conception, tests et limites connues.

</div>

## En bref

**Déclic** est un jeu de rôle en ligne conçu pour le Centre des Possibles. Il s'adresse à des jeunes en questionnement sur leur orientation ou en décrochage, qui peuvent penser ne rien savoir faire. Face à des situations du quotidien, chacun répond avec ses mots à la question « Et toi, que fais-tu ? ». Un maître du jeu (MJ), qui est une IA, y repère des compétences du référentiel ROME 4.0 (France Travail) et les cite avec les propres mots du jeune, qui garde ou refuse chacune. Le jeune repart avec une fiche qui complète son Rapport des Possibles, à apporter s'il le souhaite à l'entretien avec le psychologue ou le conseiller.

Ce n'est **ni un test, ni une note, ni un verdict** : pas de score sur les compétences, pas de classement, pas de bonne réponse (seul le questionnaire facultatif décrit plus bas donne un score, calculé sans IA et sans seuil). Les compétences sont « repérées », pas validées.

Le jeu fait relire au jeune des choses qu'il a déjà faites (création du personnage), puis lui renvoie, avec ses mots, ce que ses propositions mobilisent. Mais une réponse à « Et toi, que fais-tu ? » reste une intention, pas une réussite vécue : chez Bandura (1977), ce retour relève de la persuasion verbale, une source du sentiment d'efficacité personnelle plus faible que l'expérience de maîtrise. Un effet du jeu sur ce sentiment est donc une hypothèse à tester, pas un résultat établi ; la [[presentation|présentation]] détaille ce point.

*Né au Hackathon Azuréen #3 (Code4Sud, Nice, 18-20 novembre 2026, équipe 12, sujet 4 « détecteur du potentiel caché »), puis développé jusqu'au 6 décembre 2026. C'est un prototype : la section « Usage prévu et limites », plus bas, résume ce qui reste à régler avant un usage réel.*

> [!tip] Comment ouvrir le jeu
> **[potentiel-cache.planbhunalp.workers.dev](https://potentiel-cache.planbhunalp.workers.dev)**
>
> L'accès est protégé par un mot de passe, que Pierre communique séparément.
>
> Pour une partie de groupe, ouvrir le lien sur un ordinateur ou un projecteur (« Créer une partie »), puis rejoindre la partie avec un ou plusieurs téléphones. Le mode « Jouer seul » se lance depuis un téléphone.
>
> Sans mot de passe, les captures ci-dessous montrent les principaux écrans du jeu.

## Comment ça se joue

> [!note] À propos des captures
> Les captures viennent du mode démo du jeu : les pseudos (Lina, Sam…), les réponses et les libellés des jauges du mode solo sont fictifs. Sur l'écran de l'idée du tour, la lettre « C » vient aussi des données de démo : dans le jeu, la lettre est le type RIASEC de l'épisode (E pour « Le budget du tournoi »), comme sur la fiche. Certaines phrases de l'interface visibles sur les captures annoncent encore des éléments que la fiche n'affiche plus (voir « Usage prévu et limites »).

### En groupe : un écran commun, des téléphones et une fiche papier

**1. Rejoindre.** L'animateur ouvre la partie sur un grand écran. Les jeunes, de 1 à 6 (3 à 5 sont recommandés), la rejoignent avec leur téléphone, ou une tablette du Centre, en scannant un QR code : il n'y a rien à installer. Chacun choisit un pseudo (pas son vrai nom) et un avatar. Le cadre est annoncé sur chaque téléphone et sur l'écran commun : « Ce n'est pas un test noté. Il n'y a pas de bonne réponse à trouver : on cherche ce que toi, tu ferais. »

Avant la partie, l'animateur imprime pour chaque joueur une fiche personnage papier vierge (bouton « Fiche papier vierge » de la fiche, ou adresse du jeu suivie de `/fiche-papier.html`). Pendant le jeu, le téléphone invite chacun à y noter avec ses mots chaque compétence repérée pour lui. Cette fiche reste sur papier.

**2. Créer son personnage.** Chacun écrit sur son téléphone 1 ou 2 choses qu'il a déjà faites dans la vraie vie, « même si ça te paraît “rien” ». Le MJ en tire au plus 3 compétences de départ. Pour chacune, le jeune répond « C'est moi » ou « Pas moi ».

![Écran commun de l'étape « Ton personnage » : titre « Chacun crée son personnage sur son téléphone », encadré « Avant de jouer » et liste des joueurs](images/captures/ecran-personnages.png)
*Écran commun : chacun crée son personnage sur son téléphone.*

![Trois écrans de téléphone : accueil avec le cadre du jeu, création du personnage, compétences repérées avec les boutons « C'est moi » et « Pas moi »](images/captures/telephone-debut.png)
*Téléphone : accueil (« Ce n'est pas un test noté »), création du personnage avec ses mots, puis « Voilà ce qu'on a repéré ».*

**3. Jouer les épisodes.** Une partie compte autant d'épisodes que de joueurs, entre 3 et 6 (l'animateur peut changer ce nombre). Pour chaque épisode :

- la situation s'affiche avec une illustration et peut être lue à voix haute ;
- chacun réfléchit 30 secondes en silence, puis le groupe fait un tour de table et discute à voix haute ;
- chacun écrit ensuite sa réponse en privé sur son téléphone (90 secondes, dictée possible). Pendant l'écriture, l'écran commun indique qui a répondu, sans montrer les réponses ni qui a passé son tour (seule l'idée du tour sera affichée ensuite). La suite démarre dès que tout le monde a répondu ou passé son tour, ou quand l'animateur la lance : un minuteur à zéro ne coupe personne, et seul celui de la réflexion en silence enchaîne de lui-même sur la discussion ;
- une réponse « je ne sais pas » ouvre une aide : des débuts de phrase (« Moi, je demanderais à… », « D'abord, je… », « J'irais voir… ») et un bouton « Je passe ce tour », sans reproche.

![Écran commun pendant la réponse : « Écris ta réponse sur ton téléphone », minuteur à 1:30 et compteur « 1/4 ont répondu »](images/captures/ecran-reponses.png)
*Écran commun pendant la réponse : minuteur et nombre de joueurs qui ont répondu.*

![Trois écrans de téléphone : « À toi ! » avec les débuts de phrase et « Je passe ce tour », écran « Pas de souci » après avoir passé, carte « Ce que le MJ a repéré dans ta réponse »](images/captures/telephone-episode.png)
*Téléphone pendant un épisode : débuts de phrase et droit de passer, écran affiché après un tour passé, compétence repérée dans la réponse.*

**4. Le retour de l'épisode.** Le MJ propose « l'idée du tour », celle qui fait avancer l'histoire. L'écran commun l'affiche avec un extrait des mots de son auteur, sans son pseudo sauf s'il est d'accord, et la compétence repérée. Le choix suit une rotation, contrôlée par le serveur : tant qu'un joueur pas encore retenu a écrit une vraie réponse, l'idée est prise parmi ces joueurs. L'IA a pour consigne de ne pas tenir compte de la longueur d'une réponse, et le MJ de secours, sans IA, ne la récompense pas. L'animateur valide l'idée ou en demande une autre.

En parallèle, chaque autre réponse qui contient une action précise et citable peut recevoir une compétence, montrée seulement sur le téléphone de son auteur, qui la garde ou la refuse. Pour chaque épisode, le MJ choisit dans une liste fermée de compétences ROME 4.0 prévue pour cet épisode. Si aucune ne convient, il peut proposer l'un des 16 savoir-être du ROME (par exemple « Faire preuve d'autonomie »), signalé « repérée hors scénario, à discuter avec ton psy ».

![Écran commun « L'idée du tour » : citation d'une réponse et encadré « Compétence repérée : Élaborer, suivre et piloter un budget »](images/captures/ecran-idee-du-tour.png)
*Écran commun : l'idée du tour et la compétence repérée (« Élaborer, suivre et piloter un budget »).*

**5. Débrief et fin.** Le débrief, activé par défaut, réunit le groupe autour de trois questions, dont « Raconte une fois, dans ta vraie vie, où tu as fait quelque chose comme ça. » L'écran indique ensuite le nombre de compétences apparues dans la partie, sans classement, et chacun retrouve sa fiche sur son téléphone.

![Écran commun « On en parle ensemble » avec les trois questions du débrief](images/captures/ecran-debrief.png)
*Écran commun : le débrief et ses trois questions.*

![Écran commun de fin : « Bravo l'équipe ! » et « Ensemble, vous avez fait apparaître 15 compétences »](images/captures/ecran-fin.png)
*Écran commun : fin de partie et nombre de compétences apparues.*

### Seul, sur son téléphone

Le mode « Jouer seul » se passe de groupe et d'animateur : une histoire en 3 épisodes, plus un 4ᵉ si le jeune le souhaite (environ 4 minutes de plus), à son rythme et sans donner son nom. La partie peut être mise en pause ; elle est effacée après 24 heures sans activité.

- Après la création du personnage (que le jeune peut passer), l'écran « Ce qui te plaît » propose des étiquettes et un texte libre facultatif, effacé dès que l'histoire est choisie. Le jeu propose alors l'un des quatre univers.
- À chaque épisode, le jeune lit la situation et écrit ce qu'il ferait. S'il bloque, « Un coup de pouce ? » donne au plus deux relances, rédigées à l'avance et non par l'IA ; « Je ne sais pas » mène aux débuts de phrase et au droit de passer.
- Sa réponse fait avancer l'histoire : quatre jauges du projet, sans chiffre, peuvent monter mais ne baissent jamais ; un tour passé n'en fait bouger aucune. Une compétence repérée peut lui être proposée, à garder ou non.
- Le débrief est écrit (trois questions facultatives), et la fiche reprend un résumé de son histoire.

![Trois écrans du mode solo : « Ce qui te plaît », une histoire proposée (« Le tournoi du quartier »), les jauges du projet et une compétence repérée](images/captures/solo.png)
*Mode solo : choix de ce qui plaît, histoire proposée, jauges du projet et compétence repérée.*

### Avant et après : un questionnaire facultatif

En groupe comme en solo, un questionnaire facultatif de 10 phrases (échelle d'auto-efficacité généralisée, version française de Dumont, Schwarzer et Jerusalem, 2000) est proposé avant et après la partie, pour pouvoir tester l'hypothèse lors d'un futur pilote. Il est actif par défaut ; en groupe, l'animateur peut le retirer. Il donne un score de 10 à 40, le seul du jeu, calculé par une règle fixe, sans IA et sans seuil. C'est une mesure générale, étudiée chez des adultes et des étudiants, qui bouge peu en une séance : elle ne permet pas de conclure sur un jeune. Depuis le 6 décembre 2026, ce score n'apparaît plus sur la fiche ni ailleurs dans le jeu : il est effacé avec la partie sans avoir été lu (voir « Usage prévu et limites »). Son rôle est discuté dans la [[presentation|présentation]].

### La fiche

En fin de partie, chaque jeune retrouve sa fiche sur son téléphone, et peut l'imprimer ou l'enregistrer en PDF. Elle reprend :

- seulement les compétences qu'il a gardées, en deux parties : « Ce que tu as déjà fait » (tiré de son récit de départ) et « Ce que tu as proposé pendant le jeu » (sa réponse à une situation imaginée), chacune avec sa trace (ses propres mots) et son code ROME ;
- les types d'activités où il a montré des compétences pendant le jeu, selon les six types RIASEC du Rapport des Possibles, sans score : chaque épisode est écrit pour un type, et une compétence prend le type de l'épisode où elle a été repérée. Ce n'est pas son profil d'intérêts, qui reste celui du Rapport des Possibles ; la fiche le dit, et présente un écart entre les deux comme une question pour l'entretien ;
- des métiers à explorer, rapprochés de ces types d'activités (données O\*NET) et rangés selon les zones du Rapport des Possibles, à titre indicatif ;
- sur la version imprimable, une partie « Tes prochains pas » à écrire à la main.

Déclic ne garde rien après la partie : elle est effacée du serveur, fiche comprise, une heure après la fin (une partie abandonnée l'est après 6 heures sans activité en groupe, 24 heures en solo). Pour apporter sa fiche à l'entretien, le jeune doit donc l'imprimer ou l'enregistrer en PDF dans l'heure qui suit la partie. Pendant la partie, le récit, les réponses et, en solo, le texte « Ce qui te plaît » sont lus par un service d'IA externe, ce que le jeune apprend avant de jouer. L'IA ne reçoit ni nom ni pseudo (en groupe, les joueurs y sont « J1 », « J2 »…), et jamais les réponses au questionnaire.

![Haut de la fiche « complément à ton Rapport des Possibles » du personnage fictif Lina : compétences repérées avec leurs codes et leurs traces](images/captures/fiche.png)
*Haut de la fiche « complément à ton Rapport des Possibles », pour le personnage fictif « Lina ».*

Une page « Raconter sans jouer » (lien en bas de l'accueil du jeu) permet aussi au jeune de partir d'un récit de choses qu'il a déjà faites, sans partie. Il garde ou refuse chaque compétence repérée, puis la page prépare une « fiche de préparation d'entretien » rédigée pour le psychologue : compétences gardées avec ses mots, une question pour en parler par compétence, des pistes pour ouvrir l'entretien et des familles de métiers à explorer. Aucun récit n'y est enregistré.

## Les quatre univers

Quatre histoires, appelées « univers », sont disponibles. En groupe, l'animateur en choisit une : « Le tournoi du quartier » par défaut, seul univers à 6 épisodes et donc seul possible à 5 ou 6 joueurs ; les trois autres en comptent 4. En solo, le jeu en propose une d'après ce qui plaît au jeune.

| ![Illustration de l'univers « Le tournoi du quartier »](images/illustrations/univers-tournoi-du-quartier.png) | ![Illustration de l'univers « La scène du quartier »](images/illustrations/univers-scene-du-quartier.png) |
| :---: | :---: |
| *Le tournoi du quartier* | *La scène du quartier* |
| ![Illustration de l'univers « Le jeu de la médiathèque »](images/illustrations/univers-jeu-de-la-mediatheque.png) | ![Illustration de l'univers « Le stand de la fête de quartier »](images/illustrations/univers-stand-de-la-fete.png) |
| *Le jeu de la médiathèque* | *Le stand de la fête de quartier* |

Chaque épisode a aussi son illustration, affichée avec la situation (sur l'écran commun en groupe, sur le téléphone en solo). Par exemple :

![[images/illustrations/budget-tournoi.png|480]]
*Épisode « Le budget du tournoi »*

## Usage prévu et limites

Utilisation conseillée, à confirmer avec le Centre : 3 ou 4 épisodes le jour des passations, les 6 en séance en amont chez un partenaire. La durée d'un épisode reste à chronométrer lors des premières parties.

Avant un usage réel, le dépôt du projet liste des points à régler avec le Centre :

- **Révélations à risque.** Pendant la partie, seule l'IA lit toutes les réponses, et elle ne repère ni détresse ni maltraitance. Une même phrase invite chaque jeune, en fin de partie, à parler au psychologue ou au conseiller du Centre. Un protocole écrit reste à définir : qui lit les réponses intégrales, conduite à tenir, information préoccupante pour un mineur.
- **Animation.** Qui anime (psychologue, conseiller…), avec une notice pour l'animateur.
- **Groupes.** Si possible par tranche d'âge ; le format à un joueur avec l'animateur peut être proposé comme un choix, sans stigmatiser.
- **Histoires.** À relire par un psychologue du Centre, puis par des jeunes du Centre.
- **Pilote.** Questionnaire avant / après et suivi du taux de « Pas moi », pour vérifier que les compétences proposées restent crédibles.
- **Cadre légal.** À régler avant tout déploiement, pour les données personnelles comme pour le règlement européen sur l'IA.

Des textes du jeu restent aussi à corriger. Le jeu annonce encore au jeune que certains éléments vont « sur ta fiche, pour en parler avec le psy » : un tour passé, sa réponse écrite au débrief et le résultat du questionnaire avant / après. Depuis le 6 décembre 2026, la fiche n'affiche plus aucun de ces éléments.

## Ce qui a été fait

- **5 novembre 2026** : création du dépôt de code de l'équipe 12, à partir du modèle fourni par le hackathon.
- **19 novembre**, pendant le hackathon : premières versions du jeu en groupe (écran commun et téléphones reliés en direct), du mode solo et de la fiche, sur le modèle du Rapport des Possibles ; référentiels de compétences et de métiers (ROME 4.0 de France Travail ; O\*NET et ESCO pour les métiers) ; nom « Déclic » et identité visuelle du Centre des Possibles ; histoire « Le tournoi du quartier » et ses six épisodes illustrés ; tests et mise en ligne automatiques.
- **20 novembre** : page « Données personnelles » ; fin du hackathon et dernier état de la branche principale du dépôt Code4Sud.
- **21-22 novembre** : réflexion en silence avant la discussion, idée du tour affichée avec l'accord de son auteur, compétences privées, « Je passe ce tour », sources des choix documentées, corrections après relecture.
- **1ᵉʳ décembre** : questionnaire d'auto-efficacité avant / après ; plusieurs histoires possibles (« univers ») ; nouvelle version du mode solo.
- **2 décembre** : mode solo complet (partie reprise sur le téléphone, effacée après 24 heures sans activité) ; un module pour garder les résultats (avec un code remis par le Centre, le consentement du jeune et un espace réservé aux professionnels), construit mais désactivé : aujourd'hui, rien n'est gardé ; mot de passe d'accès au site ; vérification automatique du jeu en ligne après chaque mise à jour.
- **4 décembre** : nouvelles illustrations (couvertures des univers, suites et variantes de l'histoire, avatars, icônes des jauges) ; trois nouveaux univers, soit quatre au total ; refonte de l'interface du téléphone.
- **6 décembre** : retours de relecture ; fiche allégée (retrait de la notice et de l'encart destinés au psychologue). C'est l'état du code décrit sur ce site.
- **7 décembre** : rédaction de ce site.

Le code est vérifié par 645 tests automatisés, sans échec au 7 décembre ; les chiffres et le détail technique sont dans la [[documentation|documentation]].

## Pour aller plus loin

- [[presentation|Présentation : les choix et leurs sources]] : les choix du jeu expliqués et sourcés, du côté de la psychologie.
- [[documentation|Documentation technique]] : architecture, déroulé d'une partie et diagrammes.
- [Notes du hackathon](https://bisiaux-dev.github.io/public-vault/Hackathon-IA/)
- [Fiche du projet sur le site du hackathon](https://orientation.code4sud.fr/projets/equipe-12)
- [Code de la version du hackathon](https://github.com/Code4sud/2026-equipe-12) (branche principale) : état au 20 novembre 2026 ; la version actuelle a beaucoup évolué depuis.
