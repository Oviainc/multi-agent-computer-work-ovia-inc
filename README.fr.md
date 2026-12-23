# Multi-Agent Computer Work, un original OVIA

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines : des systèmes qui répondent, apprennent, créent, immergent, sécurisent et durent, le tout géré de bout en bout.

## Ce qu'est ce programme

Un seul lieu pour le programme de travail informatique multi-agent : des agents qui travaillent sur de vrais ordinateurs, sous Windows, macOS et Linux, qui pilotent des bureaux, des navigateurs et des terminaux, et qui mènent des sessions de code en parallèle, sous un même ensemble de règles de contrôle et une même architecture de connexion. Ce dépôt contient la carte du programme, la matrice multiplateforme et les règles sous lesquelles le travail se déroule. Les pièces elles-mêmes vivent dans leurs propres dépôts, liés ci-dessous. Rien ici n'est encore un produit fini : c'est l'échafaudage autour duquel le programme s'organise, et les documents disent clairement ce qui est vérifié, ce qui relève de la conception et ce qui reste ouvert.

## Les pièces déjà en mouvement

- **NOCA** (fork : https://github.com/Oviainc/noca-ovia-inc, forké le 22 décembre 2026). Un agent d'utilisation d'ordinateur dont les contrôles sont tenus hors du modèle : l'agent tourne dans un bac à sable, planifie et agit par des outils de bureau, de navigateur et de terminal sur une machine cible isolée, et travaille sous approbations d'outils et avec une trace d'actions enregistrée. Verdict du fork : à garder comme référence, en attendant l'évaluation d'usage. Apache 2.0 en amont.
- **Switch** (fork : https://github.com/Oviainc/switch-ovia-inc, forké le 23 décembre 2026). Des salles de projet partagées pour agents de code : des coéquipiers IA open source qui travaillent aux côtés d'une équipe dans Slack, Teams, Discord, Telegram et Mattermost, avec une console qui s'installe sous macOS, Windows et Linux et un serveur qui peut être auto-hébergé. Verdict du fork : à garder comme référence ; la licence en amont (Apache 2.0 plus Commons Clause) interdit de vendre le logiciel ou un dérivé, donc le fork est une référence de conception, pas une base de construction.
- **Agent of Empires** (fork en préparation le 23 décembre 2026 ; lien à ajouter : https://github.com/Oviainc/agent-of-empires-ovia-inc). Des sessions d'agents de code en parallèle, isolées par worktrees git, suivies depuis un tableau de bord terminal tmux et un tableau de bord web servi par l'outil lui-même. Tourne sous Linux et macOS, et sous Windows par WSL2.

## La couche de connexion : le tunnel

Le programme s'organise autour d'un tunnel, à la manière des sessions à distance ConnectWise. Chaque machine du programme, Windows, macOS ou Linux, fait tourner un petit agent qui se connecte vers l'extérieur, par un tunnel, jusqu'à un point de session central unique. La connexion part du côté de la machine, donc une machine est joignable et pilotable sans accès entrant, sans ports ouverts, et sans être sur le même réseau que l'opérateur. Chaque machine porte sa propre identité au point central, et les sessions s'ouvrent contre cette identité.

Le tunnel est une règle de conception du programme, pas un composant construit. Aucune des trois pièces ci-dessus ne le fournit à elle seule : NOCA attend ses contrôleurs joignables par des services HTTPS sur la machine cible, et les sessions d'Agent of Empires restent sur la machine hôte où elles tournent. Combler ce manque est la raison d'être de ce dépôt.

## La couche de session : contrôles de pilotage et discussion directe

Une session par le tunnel transporte deux choses côte à côte : les contrôles de pilotage (bureau, navigateur, terminal, ou session d'agent de code, selon la pièce) et un canal de discussion directe à l'intérieur de la session elle-même. L'opérateur peut parler directement à la session de la machine, et à la personne assise devant cette machine, sans passer à un autre outil, comme la discussion voyage à l'intérieur d'une session d'assistance à distance ConnectWise. La discussion fait partie de l'enregistrement de la session : elle est journalisée avec les preuves de la session, donc ce qui a été dit se tient à côté de ce qui a été fait. Comme le tunnel, le canal de discussion en session fait partie de l'architecture autour de laquelle ce dépôt s'organise, pas un composant déjà construit.

## Règles de contrôle

Les règles de contrôle viennent du travail NOCA et s'appliquent à tout le programme, par-dessus le tunnel :

- **Aucun identifiant dans le bac à sable de l'agent.** Les identifiants des fournisseurs restent hors du bac à sable et rejoignent le travail par un routeur ou une porte équivalente, jamais comme fichiers ou valeurs que l'agent détient lui-même.
- **Approbation liée à l'action exacte.** Une approbation couvre l'action précise montrée, pas une classe d'actions et pas la session dans son ensemble.
- **Preuves avant la clôture d'une tâche.** Une tâche se clôt sur des preuves enregistrées : la trace des actions, le journal de session, l'enregistrement de la discussion et le résultat, ouverts à l'inspection.
- **Cibles jetables pour les essais.** Les expériences tournent contre des comptes cibles ou des machines virtuelles jetables, donc un essai peut être écarté en entier.

## La matrice

La matrice multiplateforme est la colonne vertébrale du programme et vit dans [MATRIX.fr.md](MATRIX.fr.md) : une ligne par pièce, sa position sous Windows, macOS et Linux, ce qu'elle peut piloter, et les règles de contrôle qui s'y appliquent. Les cellules reposent sur les dossiers de fork vérifiés ; tout ce qui n'est pas encore vérifié est marqué comme tel plutôt que rempli au jugé.

## Histoire

Le programme est né de trois arrivées en deux jours. NOCA est arrivé le premier, forké le 22 décembre 2026 sur un ordre de le forker et de voir comment l'utiliser, et il a apporté la forme de contrôle avec lui : un agent dans un bac à sable, des identifiants tenus à l'extérieur, des approbations sur les actions, et une trace enregistrée qu'un évaluateur peut lire. Switch a suivi le 23 décembre 2026, apportant des salles partagées où agents et personnes travaillent dans les mêmes plateformes de discussion, et Agent of Empires est arrivé le même jour, apportant des sessions de code en parallèle tenues séparées par des worktrees. Chaque pièce résout une couche différente du même problème, et chacune suppose que les machines sur lesquelles elle travaille sont simplement joignables. La décision de Ja du 23 décembre 2026 a nommé la couche manquante : la connexion devrait être un tunnel, comme ConnectWise, avec la discussion à l'intérieur de la session. Ce dépôt est le lieu où les pièces, la matrice et cette architecture de connexion sont tenues ensemble comme un seul programme, pour que la prochaine construction parte d'une carte plutôt que de trois forks séparés.

Des questions ?

Licence : Libre d'exécution et de lecture. Chacun peut télécharger, exécuter et lire ce dépôt, y compris au sein d'une entreprise, sans frais. La redistribution, la revente, l'hébergement comme service et l'intégration dans un produit payant exigent une licence OVIA écrite. Copyright OVIA. Tous les autres droits réservés.
