---
title: "Présentation : les choix de Déclic et leurs sources"
tags: [declic, psychologie, auto-efficacite, orientation, jeu-de-role, sources]
auteur: "Pierre"
statut: version du 7 décembre 2026
---

Cette page explique les choix de Déclic et les recherches qui les appuient, à partir de la théorie de l'auto-efficacité de Bandura ; le jeu est présenté sur [[index|la page d'accueil]] et dans [[documentation|la documentation]].

> [!note] Ce que cette page affirme, et ce qu'elle n'affirme pas
> Déclic est un prototype, né au Hackathon Azuréen #3 (Code4Sud, Nice, novembre 2026) pour le Centre des Possibles. **Son effet n'a pas été évalué** : l'effet attendu sur le sentiment d'efficacité est une hypothèse à tester, ce que le dépôt du projet (ses fichiers de code et documents, dont le README qui le présente) dit lui-même. Les références, tirées d'autres contextes, justifient des choix ; elles ne montrent pas que le jeu fonctionne. La page décrit le code au 6 décembre 2026 ; les captures viennent du mode démo, aux personnages inventés.

**Déclic en bref.** En groupe, 1 à 6 jeunes jouent devant un écran commun, chacun sur son téléphone, avec un animateur. Le maître du jeu (MJ), une IA, repère d'abord des compétences dans ce que chacun raconte avoir déjà fait (le « récit de départ »), puis mène 3 à 6 épisodes (par défaut) d'une histoire où chacun répond en privé à « Et toi, que fais-tu ? ». Il retient la réponse d'un joueur, l'« idée du tour », affichée sur l'écran commun, et propose en privé, sur une carte, une compétence du référentiel ROME 4.0 à chaque joueur dont la réponse décrit une action précise. La partie finit par un débrief et une fiche, complément au Rapport des Possibles, à reprendre avec le psychologue. Il existe aussi un mode solo.

## 1. Le problème visé

Le dépôt vise des jeunes « en questionnement sur leur orientation ou en situation de décrochage, qui peuvent penser ne rien savoir faire » (14 à 25 ans selon la spécification du jeu, « à partir de 15 ans, sans âge maximum » selon le README), alors qu'ils « gardent leurs frères et sœurs » ou « tiennent un budget serré ».

Le jeu vise donc cette croyance plus que l'information sur les métiers. La psychologie de l'orientation appuie ce choix : le sentiment d'être capable de suivre la formation et d'exercer un métier est lié au type et au nombre de métiers envisagés (Betz & Hackett, 1981), celui de pouvoir décider de son orientation, à l'indécision (Taylor & Betz, 1983 ; Choi et al., 2012) ; la théorie sociocognitive de la carrière place le sentiment d'efficacité et les attentes de résultat en amont des intérêts, puis des buts et des choix (Lent et al., 1994), modèle soutenu par une méta-analyse (Sheu et al., 2010).

Déclic n'est pas un nouveau test : selon le README, il « n'agit pas sur la mesure du Rapport des Possibles : il prépare son interprétation en entretien ». L'équipe suppose, sans l'avoir vérifié, que les questionnaires avantagent ceux qui savent déjà parler d'eux ; le jeu part des mots du jeune.

Une partie du public relève de la littérature sur les jeunes NEET (ni en emploi, ni en études, ni en formation). Dans une cohorte britannique, ceux-ci se disent aussi attachés au travail que leurs pairs mais déclarent moins de compétences transversales, perception que les auteurs jugent probablement exacte ; l'étude ne montre donc pas une sous-estimation de soi (Goldman-Mellor et al., 2016). La situation NEET est aussi associée aux troubles psychiques et à la consommation de substances (Gariépy et al., 2022). Lecture faite pour ce site, non par l'équipe : ne pas présumer un manque de motivation.

## 2. Le cadre : l'auto-efficacité

Pour Bandura (1977), les attentes d'efficacité personnelle déterminent si l'on se lance dans une conduite, l'effort qu'on y met et la persistance face aux obstacles. Elles se distinguent des attentes de résultat : penser qu'une conduite mène à un résultat n'est pas se croire capable de l'adopter.

| Notion | Question du jeune | Ce qu'en fait Déclic |
| --- | --- | --- |
| Efficacité personnelle | « Est-ce que je suis capable de gérer un budget ? » | La cible, à titre d'hypothèse : la carte nomme une action que le jeune a proposée. |
| Attente de résultat | « Est-ce que ça me mènera à un métier ? » | Rien n'est promis : la fiche parle de « pistes de réflexion, pas un résultat de test ». |

L'auto-efficacité porte sur des domaines précis et se distingue de l'estime de soi (Bandura, 1997), alors que « je ne sais rien faire » est une croyance globale. Déclic travaille la reconnaissance de compétences déjà mises en œuvre, avec l'hypothèse qu'elle peut nourrir le sentiment d'efficacité dans des domaines liés à l'orientation, encore à préciser.

## 3. Les quatre sources de l'auto-efficacité

Bandura (1977) nomme quatre sources. **Le dépôt ne parle explicitement que de la maîtrise et de la persuasion** : les lignes « Vicariance » et « États émotionnels » sont une lecture du jeu faite après coup.

| Source | Ce que dit la recherche | Ce que fait Déclic | Limite |
| --- | --- | --- | --- |
| Maîtrise (réussites vécues) | La plus forte : dans une méta-analyse de 61 études sur l'efficacité scolaire, de loin le lien propre le plus fort avec le sentiment d'efficacité (Byars-Winston et al., 2017). | Le récit de départ fait écrire des choses déjà faites ; le débrief fait relier une idée du jeu à un fait vécu. | Le jeu n'en crée pas (voir sous le tableau). La méta-analyse est corrélationnelle. |
| Vicariance | En général moins forte : les attentes nées du seul modelage sont plus faibles et plus fragiles (Bandura, 1977). | *Lecture du jeu.* Le tour de table fait entendre les idées des autres ; l'idée du tour s'affiche avec sa compétence. | Absente en solo. Voir l'idée d'un autre retenue peut pousser à se comparer. |
| Persuasion verbale | Plus faible, mais pas nulle (Bandura, 1977). Un retour aide moins quand l'attention passe de la tâche à la personne (Hattie & Timperley, 2007 ; Kluger & DeNisi, 1996) ; l'éloge exagéré fait éviter les défis aux enfants à faible estime d'eux-mêmes (Brummelman et al., 2014). | La carte décrit l'action avec les mots du jeune (« Tu as proposé de … »), sans adjectif sur la personne ni « bravo ». | Le message vient d'une IA : on ne sait pas quel crédit un jeune lui accorde. |
| États émotionnels | L'anxiété entre dans le jugement de sa capacité (Bandura, 1977) ; la sécurité psychologique est associée aux conduites d'apprentissage en équipe (Edmondson, 1999). | *Lecture du jeu.* « Ce n'est pas un test noté » ; réponse privée, droit de passer, pseudo, aucun score. | Rien ne mesure ce que ressent le jeune, et l'IA ne repère pas une détresse. |

La première ligne est la plus importante : un jeu ne produit pas de réussite vécue, ce que le README dit aussi. Il peut aider à relire des réussites passées et donner un retour informatif sur une action proposée ; le reste se joue en entretien.

![Trois écrans de téléphone en début de partie](images/captures/telephone-debut.png)
*Début de partie (mode démo) : accueil, création du personnage, compétences à garder ou refuser.*

## 4. Choisir, sans note ni sanction

La théorie de l'autodétermination pose trois besoins : autonomie, compétence, appartenance (Deci & Ryan, 2000). Offrir des choix augmente la motivation intrinsèque (Patall et al., 2008). D'où deux principes : le jeune choisit, et rien ne note ni ne sanctionne une réponse. Cela n'exclut pas tout sentiment d'échec, et cela a un coût : une efficacité solide se construit aussi en surmontant des difficultés (Bandura, 1997), ce que Déclic ne prétend pas faire.

- **Compétences** : le jeune garde ou refuse chacune ; seules les compétences gardées vont sur la fiche.
- **Droit de passer** : trois débuts de phrase, un étayage au sens de Wood et al. (1976), ou « Je passe ce tour » ; l'écran commun ne montre jamais qui a passé.
- **Jauges** (en solo ; en groupe, selon le réglage « histoire vivante », désactivé par défaut) : elles suivent l'avancée de l'histoire, ne baissent jamais et n'évaluent pas le jeune.
- **Rotation** : en groupe, l'idée du tour revient d'abord aux joueurs pas encore retenus qui ont écrit une vraie réponse (vérifié par le serveur, le programme du jeu, sans IA), ce qui rejoint les travaux sur l'égalité de statut en petit groupe (Cohen & Lotan, 1995).
- **Aucun** score, classement ni verdict ; aucun nom affiché sans accord.

![Trois écrans de téléphone pendant un épisode](images/captures/telephone-episode.png)
*Pendant un épisode (mode démo) : débuts de phrase, droit de passer (la phrase « C'est juste noté sur ta fiche » n'est plus exacte : voir section 7), carte « à vérifier avec ton psy ».*

## 5. La posture du MJ (une IA)

- **Rogers (1957)** décrit les conditions relationnelles du changement thérapeutique, qu'une IA ne peut pas offrir ; Déclic n'en reprend que le non-jugement.
- **L'entretien motivationnel** (Miller & Rollnick, 2023) : le jeu propose des noms de compétences ; c'est en entretien que le jeune peut dire lui-même ses ressources.
- **L'approche narrative** (Savickas, 2005 ; Savickas et al., 2009) : on construit sa carrière par un récit qui donne du sens à ses conduites ; le jeu garde les mots du jeune comme trace.

**Ce que reçoit l'IA** : ni nom ni pseudo, et des réponses présentées dans un ordre tiré au hasard, car un modèle de langage qui juge est sensible à l'ordre de présentation ; il tend aussi à favoriser les réponses longues (Wang et al., 2024 ; Zheng et al., 2023), même si ces études comparent deux réponses et que le MJ en lit jusqu'à six.

Un modèle de langage peut s'écarter de sa consigne : chaque règle qui peut l'être est donc vérifiée par le serveur (forme de la carte, citation exacte, code ROME, termes sensibles pendant les épisodes). Si la citation ou le code ne passe pas, un MJ de secours sans IA prend le relais. L'animateur peut remplacer l'idée du tour, mais un superviseur humain tend à se fier à l'automate sans vérifier (Parasuraman & Manzey, 2010) : ce veto est un garde-fou limité.

## 6. Le jeu de rôle comme outil

- **Daniau (2016)**, dans une recherche-action, décrit un jeu de rôle suivi d'un débriefing ; pour Crookall (2010), le débriefing est essentiel pour apprendre par la simulation ; dans Déclic, le débrief est activé par défaut.
- **Sitzmann (2011)** : en formation professionnelle, le sentiment d'efficacité est 20 % plus élevé avec un jeu de simulation, mais avec de forts indices de biais de publication.
- **Wouters et al. (2013)** : les jeux sérieux font mieux que l'enseignement classique pour l'apprentissage (d = 0,29), sans être plus motivants.
- **Keller et al. (2023)** : Like2be, jeu d'orientation évalué auprès de 809 adolescents, élargit l'horizon des choix mais fait peu réfléchir sur ses propres aptitudes, la cible même de Déclic.

Un seul de ces travaux évalue un jeu d'orientation, aucun ne porte sur des jeunes en décrochage. Trois d'entre eux trouvent plus d'effet quand le jeu est complété par autre chose, enseignement ou accompagnement (Sitzmann, 2011 ; Wouters et al., 2013 ; Keller et al., 2023), ce que Clark et al. (2016) ne retrouvent pas. Le mode solo, jouable sans adulte, appelle donc le plus de prudence.

## 7. La mesure : l'échelle d'auto-efficacité générale (GSE)

Pour tester l'hypothèse en pilote, le jeu propose avant et après la partie la GSE de Schwarzer et Jerusalem (1995) : 10 phrases, score de 10 à 40, en version française de Dumont et al. (2000), publiée sur une page web et dont nous n'avons trouvé aucune validation. Ses limites :
- **Elle est générale**, alors qu'une échelle doit porter sur un domaine précis (Bandura, 2006) ; le README la dit « un trait général, qui bouge peu en une séance », et note qu'un écart avant/après « peut refléter l'envie de bien répondre ».
- **Le recalibrage** : l'intervention peut changer la façon dont on juge sa propre échelle, ce qui fausse l'avant/après ; Howard (1980) propose un prétest rétrospectif.
- **Le public** : nous n'avons trouvé aucune étude chez des jeunes en décrochage.

**État au 6 décembre 2026.** Le questionnaire, facultatif, est proposé par défaut en groupe comme en solo. Le score n'est jamais envoyé à l'IA et n'est plus affiché nulle part depuis son retrait de la fiche le 6 décembre.

> [!note] Ce que cela veut dire, honnêtement
> Le score est calculé puis effacé sans être lu : sans protocole de pilote, le questionnaire n'a pas d'usage. Et des textes du jeu promettent encore au jeune que le résultat du questionnaire (« seul le psy verra le résultat, sur ta fiche »), le tour passé et la réponse au débrief iront sur la fiche, qui ne les affiche plus. Il faudra corriger ces textes ou rétablir ces éléments.

## 8. Le psy dans la boucle

Les interventions d'orientation qui impliquent un conseiller ont plus d'effet que les autres (Whiston et al., 2017). Dans 47 interventions d'aide à la recherche d'emploi, seules celles qui développent des compétences **et** soutiennent la motivation favorisent l'emploi (Liu et al., 2014) : Déclic ne couvre au mieux que le second versant.

**« À vérifier avec ton psy »** figure sur chaque carte et en tête de la fiche. Des quatre étapes de la validation des acquis non formels (identifier, documenter, évaluer, certifier ; Conseil de l'Union européenne, 2012), la fiche ne couvre que les deux premières.

**L'effet Barnum** : on accepte volontiers comme juste une description de soi vague et flatteuse (Forer, 1949). La carte décrit donc une action (sauf, au récit de départ, certaines phrases « Tu sais… » du MJ de secours), cite les mots exacts du jeune et prend son code dans une liste fermée ; le jeune peut répondre « Pas moi ». L'effet de ces précautions n'a pas été mesuré, et le taux de « Pas moi » renseignera sur l'acceptation, pas sur la justesse.

**Le type RIASEC** d'une compétence repérée dans une réponse à un épisode est celui de cet épisode (les savoir-être hors scénario et les compétences du récit de départ n'en ont pas). Ce type, choisi par l'équipe et pas encore relu par un psychologue, dépend des épisodes joués ; la fiche précise que ce n'est pas un profil d'intérêts. Les métiers « à explorer » qui en découlent sont une amorce de discussion, pas une orientation.

![Haut de la fiche d'un personnage fictif](images/captures/fiche.png)
*Haut de la fiche (mode démo, personnage fictif) : compétences repérées, codes et traces.*

## 9. Confidentialité, en bref

Pas de compte ni de nom. Le récit et les réponses partent vers un service d'IA externe, ce que le jeune apprend avant de jouer. La partie est effacée du serveur une heure après la fin, et il n'y a pas de base de résultats en production : la fiche se garde imprimée ou en PDF. La page « Données personnelles » du jeu n'est plus à jour sur les fournisseurs d'IA ni sur le contenu de la fiche (section 7). Avant un usage réel restent à faire, selon le dépôt, l'intégration au traitement de données du Centre et un protocole pour les révélations à risque. Détails dans [[documentation]].

## 10. Ce qu'on ne sait pas, et questions ouvertes

- **L'effet du jeu** et **l'accord entre l'IA et des psychologues** n'ont pas été mesurés.
- **La crédibilité des compétences** aux yeux des jeunes ne se connaîtra qu'en pilote.
- **Les textes des histoires** n'ont été relus ni par un psychologue ni par des jeunes du Centre.

Des précédents existent : chez 66 chômeurs répartis au hasard, 8 séances de modelage comportemental ont augmenté, par rapport à un groupe témoin, l'auto-efficacité générale et la recherche d'emploi, et le retour à l'emploi chez ceux dont l'efficacité de départ était basse (Eden & Aviram, 1993). Pour les jeunes NEET, Mawn et al. (2017) jugent les preuves de qualité limitée ; dans les trois essais de bonne qualité, l'écart d'emploi entre groupes est de 4 % : une partie de jeu ne peut pas promettre davantage.

**Questions pour une psychologue du travail**, sur l'usage envisagé (voir [[index#Usage prévu et limites|la page d'accueil]]) :

1. **Animation.** Qui anime ? Faut-il une notice pour l'animateur ?
2. **Mesure.** Garder la GSE, ou préférer une échelle de décision d'orientation (CDSE-SF ; Betz et al., 1996 ; existence d'une version française validée non vérifiée), l'ASKU (3 phrases, version française publiée : Décieux et al., 2020) ou des phrases propres à Déclic (Bandura, 2006) ? Avec un prétest rétrospectif ? Qui lit le score ?
3. **Fiche.** L'entretien dure 15 minutes selon le Centre : par quelle partie de la fiche commencer ?
4. **Tours passés et débrief.** Les remettre sur la fiche, ou leur retrait protège-t-il mieux le jeune ?
5. **Mode solo** : le réserver à l'avant ou à l'après d'un entretien ?
6. **Révélations à risque.** Quelle conduite tenir si une réponse évoque une détresse ?
7. **Vicariance.** La renforcer, au risque de pousser à se comparer ?
8. **Vocabulaire.** « Psy », « compétence repérée », « trace » conviennent-ils ?

Les références complètes sont sur [[references|la page Références]].
