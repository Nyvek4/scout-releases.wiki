# Régie

La régie est la fenêtre ADMIN, sur l'écran de l'opérateur. Elle sert à démarrer et suivre l'animation, forcer une fiche, régler la voix et arrêter le robot en cas de besoin.

## Repérer les zones

![La régie au repos](images/regie-repos.png)

- En haut : le bouton « Réglages », les voyants (Hub, Scout, Caméra, Voix, Écrans) et les boutons STOP et PANIC, toujours visibles.
- Sous la barre : le bandeau d'animation, avec le bouton « Démarrer l'animation » ou « Mettre en veille ».
- Au milieu : le choix du contexte, puis les commandes du contexte actif.
- À droite : les panneaux Scout (le robot), Voix, Coûts IA, Recherche web, Caméra et Écrans, et l'interrupteur « Mode expert ».

## Démarrer l'animation

Au lancement, Scout est en veille et ne bouge pas : le bandeau indique « Scout est en veille ».

1. Contrôler les voyants (voir [Premier lancement](Premier-lancement)).
2. Cliquer sur « Démarrer l'animation », ou choisir directement « Animation prompts IA » dans la ligne « Contexte » : un choix de contexte depuis la régie vaut démarrage. Depuis le contexte « Veille » (cas du premier lancement), « Démarrer l'animation » passe sur « Animation prompts IA ». Le robot s'éveille, la caméra s'ouvre, l'écran passe à l'attente et la voix démarre avec l'animation.

Le contexte « Veille » met Scout au repos, ferme la caméra et affiche l'écran « Scout se repose ». Pour arrêter proprement, cliquer sur « Mettre en veille ».

## Pendant une animation

![La régie pendant une animation](images/regie-animation.png)

Le bandeau indique « Animation en cours ». Le panneau du contexte « Animation prompts IA » a deux blocs :

- « Fiche affichée » : le niveau, le numéro et le titre de la carte, le nombre de scans de cette fiche, l'heure d'affichage et le temps restant avant le retour à l'attente (45 s sans scan par défaut). Trois boutons : « Présenter la fiche » (Scout redit les phrases de base de la carte), « Lancer la vidéo » (avec sa durée) et « Revenir à l'attente ».
- « Conversation » : l'état de Scout (« Scout écoute », « Scout parle », « Scout voix coupée »), la dernière question entendue, la dernière réponse, le coût de la session et le bouton « Nouvelle personne », qui efface la conversation en cours et revient à l'attente. À utiliser entre deux visiteurs.

La vidéo est muette (lecture automatique imposée par le navigateur) ; Scout s'interrompt quand elle démarre et reste à l'écoute. Sans réseau, la vidéo est masquée d'elle-même et la fiche reste affichée.

## Forcer une fiche

Quand une carte est illisible, ou pour une démonstration, descendre jusqu'à « Forcer une fiche » : saisir le numéro de la carte (de 1 à 35) puis cliquer sur « Afficher », ou cliquer sur une carte de la grille (au clavier, les flèches déplacent et Entrée affiche). Les cartes déjà scannées dans la session sont cochées.

![Forcer une fiche, caméra et écrans](images/regie-forcer-fiche.png)

La caméra du robot s'ouvre seule avec « Animation prompts IA » ; si le robot n'est pas encore prêt, elle s'ouvre dès qu'il l'est, et la douchette marche entre-temps. Une douchette USB fonctionne comme un clavier dès que la fenêtre de la régie est active (le scan se termine par Entrée) ; pour s'en servir sans caméra, choisir la source « Aucune (douchette ou saisie) » dans le panneau « Caméra » en mode expert.

## Voix

Le panneau « Voix » démarre avec l'animation. « Arrêter » coupe la voix : la fiche s'affiche et le robot garde ses émotions, mais la conversation s'arrête. « Démarrer » la relance. Les listes « Voix » et « Mode » s'appliquent à la prochaine ouverture de la session de voix ; la ligne en dessous indique ce qui est en cours et ce qui suivra. « Préparer la voix » est décrit dans [Premier lancement](Premier-lancement).

Le panneau « Coûts IA » donne la dépense de la session et du mois. Le panneau « Recherche web » montre la dernière recherche faite par Scout en dernier recours : la régie la voit, pas les visiteurs.

## STOP et PANIC

![PANIC actif](images/regie-panic.png)

| Commande | Effet | Reprise |
| --- | --- | --- |
| Espace, ou bouton « STOP » | Arrête tout mouvement et vide la file d'actions. Un bandeau « Arrêt actif » apparaît ; mouvements, changement de contexte, scans et forçages sont refusés (un scan ne relance pas). | Cliquer sur « Réarmer ». L'animation reprend. |
| Échap, ou bouton « PANIC » | STOP, robot en veille, voix coupée et contexte gelé. Le bandeau « PANIC : contexte gelé » apparaît. | Cliquer sur « Réarmer », puis sur « Démarrer l'animation ». |

Les raccourcis marchent dans toute la fenêtre, y compris dans le panneau du contexte ; dans un champ de texte, Espace reste un espace. Quand la fenêtre « Réglages » est ouverte, Échap la ferme sans déclencher PANIC.

Ultime recours : débrancher l'alimentation du robot (pas l'USB).

## Mode expert

![Mode expert](images/regie-expert.png)

L'interrupteur « Mode expert » affiche les réglages fins. Il est refermé à chaque ouverture de la régie. On y trouve notamment :

- le panneau Scout : « Réveiller », « Endormir », émotions de test, volume du robot ;
- le tableau des contextes installés ;
- les réglages du contexte : délai de retour à l'attente (de 10 à 600 s), essai « carte inconnue », scans de la session, commandes envoyées ;
- le panneau Caméra : source (caméra du robot, webcam, aucune), aperçu, « Forcer un QR » ;
- le panneau Journal des événements, qui n'affiche ni le texte d'un QR ni une transcription.

### Vie du robot

La bascule « Vie du robot » (panneau Scout, mode expert) active de petits mouvements de repos : respiration des antennes, léger balancement de la tête, coups d'œil toutes les 4 à 12 s, regard tourné vers la personne qui parle si le micro du robot la repère, et de temps en temps (plusieurs minutes) un petit geste de la bibliothèque d'émotions, avec son son. Le robot ne bouge ainsi que si l'animation est démarrée, le robot réveillé, sans mouvement ni parole en cours, ni STOP, PANIC ou mouvements retenus ; il s'arrête net sur STOP et reprend doucement après une parole ou une émotion. La bascule ne fait rien bouger par elle-même. Son état s'affiche à côté : « active (profil) », « en attente » (conditions non réunies) ou « coupée ». Le profil (calme, curieux, joueur) et l'intensité (0 à 1) se règlent dans `settings.vie` du contexte ; la bascule revient au réglage du contexte au redémarrage de l'application.

### Ce que Scout comprend tout seul (0.3)

- **Cartes demandées à la voix** : « montre-moi la carte 12 », « une carte sur les devis ? » ; Scout affiche la carte
  sur l'écran public pendant qu'il répond, et fait de même quand il oriente vers une autre carte. Refusé pendant un STOP
  ou un PANIC.
- **Écoute adressée** : Scout répond aux phrases qui lui sont destinées (son nom, une question qu'on lui pose de face,
  un échange en cours) et ignore les conversations des visiteurs entre eux. Le panneau Voix affiche « Ignoré : pas pour
  Scout » et la raison, jamais le texte. Le mode « répondre à tout » se règle dans le contexte (`voice.ecoute`).
- **Carte difficile à lire** : si un QR reste visible sans pouvoir être lu pendant 3 s (flou, trop loin, reflet),
  l'écran affiche « Carte non reconnue » avec le conseil d'approcher la carte et de la tenir droite.
- **Visiteur au premier plan** : quand la vie du robot est active, la tête suit doucement le visage le plus proche.
- **Recherche web** : actualité et culture générale, avec des garde-fous ; pas de recherche sur la politique, la
  religion, la santé ou le droit personnels.

## Arrêter

1. Cliquer sur « Mettre en veille » : le robot passe en veille.
2. Fermer la fenêtre de la régie (sur Mac, Cmd-Q). Scout demande « Quitter Scout ? » : « Quitter Scout » arrête l'animation et ferme les écrans, « Continuer l'animation » annule.
3. Scout arrête lui-même le pilote du robot en quelques secondes (le robot se met en veille). Débrancher ensuite le robot. Si le pilote venait de Reachy Mini Control, le fermer.

Les journaux sont dans le dossier indiqué par « Réglages », section « À propos » : sur Mac `~/Library/Application Support/scout/logs/`, sous Windows `%APPDATA%\scout\logs\`.
