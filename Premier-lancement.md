# Premier lancement

Ce qu'il faut faire une fois, après l'[installation](Installation) : enregistrer les clés, vérifier les périphériques et préparer la voix.

## Ouvrir Scout

Au premier lancement, une seule fenêtre s'ouvre : la régie, titrée « Scout · régie ». Ouvrir la fenêtre des visiteurs depuis le panneau « Écrans », bouton « Ouvrir l'écran public » ; Scout la rouvre seul aux lancements suivants. Voir [Écrans spectateurs](Ecrans-spectateurs).

Une répétition sans robot, caméra ni micro (badge « Simulation » sous le nom de la régie) se prépare avec l’équipe technique.

## Installation du pilote du robot (une fois)

Au tout premier lancement en mode réel, Scout installe le pilote du robot (le daemon Reachy Mini officiel, version 1.11.0) dans son dossier de données : macOS `~/Library/Application Support/scout/robot-runtime/`, Windows `%LOCALAPPDATA%\scout\robot-runtime\`. Rien à faire : le voyant « Scout » affiche « installation » avec un pourcentage, et le panneau Scout de la régie montre une barre d'avancement et l'étape en cours (téléchargement, puis « Préparation des modules audio et vidéo », la plus longue après le téléchargement). Il faut une connexion Internet (jusqu'à 450 Mo à télécharger) et environ 3 Go libres ; compter environ 5 minutes la première fois (mesuré le 04/11 : 1 minute de téléchargement, puis environ 4 minutes de préparation des modules audio et vidéo). Ensuite, Scout démarre le pilote tout seul à chaque lancement (une à deux secondes) et l'arrête à la fermeture.

- Sans réseau : « Pas d'accès à Internet », Scout réessaie tout seul toutes les 30 secondes. Le reste de la régie fonctionne déjà (fiches, écrans).
- Disque plein ou fichier invalide : le panneau Scout l'explique ; libérer de la place puis, en mode expert, cliquer sur « Réessayer l'installation ».
- Une installation interrompue (app fermée, coupure) reprend là où elle s'était arrêtée au lancement suivant.

Reachy Mini Control n'est plus nécessaire. S'il est ouvert, Scout utilise son daemon (« daemon déjà lancé par une autre application ») sans jamais l'arrêter ; quand Control est quitté, Scout relance son propre pilote après quelques secondes.

> Réservé à l'équipe technique (l'opérateur n'a rien à configurer). Pour revenir à l'ancien fonctionnement (daemon lancé par Reachy Mini Control ou en ligne de commande), ajouter `"robot_daemon": "external"` dans `config.json` du dossier de données, ou lancer Scout avec la variable `SCOUT_DAEMON=external` (adresse : `SCOUT_DAEMON_URL`, par défaut `http://127.0.0.1:8000`). Réglages, section « Robot », ligne « Daemon », indique le mode en cours.

## Enregistrer les clés

Au premier lancement, aucune clé n'est enregistrée. La régie le signale par un bandeau, qui ne bloque rien : « Conversation désactivée : ajoutez vos clés dans Réglages ». Cliquer sur le bandeau ou sur « Réglages ».

![Réglages au premier lancement, sans clé](images/reglages-premier-lancement.png)

Dans la section « Clés », deux fournisseurs : OpenAI et ElevenLabs.

1. Coller la clé dans le champ du fournisseur.
2. Cliquer sur « Enregistrer ». Le champ se vide aussitôt : une clé n'est jamais réaffichée.
3. Cliquer sur « Vérifier » : Scout interroge le fournisseur sans rien dépenser. L'état s'affiche à côté du nom : « Valide », « Refusée », « Non vérifiée » ou « Vérification impossible (réseau) », suivi de la source de la clé.

Les clés sont rangées dans le trousseau de l'ordinateur (trousseau macOS, gestionnaire d'identifiants de Windows). « Effacer » les retire du trousseau. Une clé enregistrée ici passe avant celle d’un fichier de configuration (source « fichier ») ; seule une source « environnement » garde la priorité, et « Effacer » ne la retire pas : prévenir l’équipe technique.

Une clé enregistrée pendant que la voix tourne sert au prochain démarrage de la voix : panneau « Voix », « Arrêter » puis « Démarrer ». Si une action échoue, le message en bas de « Réglages » en donne la cause (par exemple « trousseau inaccessible »).

Ne jamais envoyer une clé dans un message, une issue ou un journal.

À quoi servent les clés : OpenAI fournit les réponses de Scout, ElevenLabs sa voix et l'écoute ; OpenAI sert aussi de repli quand ElevenLabs manque. La clé OpenAI est indispensable à la conversation ; sans clé ElevenLabs, Scout parle et écoute avec OpenAI.

Sur la capture, le texte sous « Clés » parle de simulation : en usage réel, il indique que les clés sont conservées dans le trousseau de l'ordinateur.

## Choisir les périphériques

Toujours dans « Réglages », section « Périphériques » : caméra, microphone, sortie audio. Par défaut, « Choix automatique ». « Actualiser la liste » relit les périphériques branchés sans ouvrir la caméra ni le micro. Un choix s'applique à la prochaine ouverture : le micro et la sortie au prochain démarrage de la voix. La caméra choisie ici ne sert qu'à la source « Webcam » ; « Animation prompts IA » ouvre toujours la caméra du robot.

Le robot expose une carte audio « Reachy Mini Audio » et une caméra : s'ils n'apparaissent pas, voir [Dépannage](Depannage).

La section « Robot » donne l'adresse du pilote du robot, qui le gère (« Géré par Scout » ou « Externe »), son état et sa version. « Tester la connexion » interroge le pilote sans faire bouger le robot. La section « À propos » donne la version, la révision, et les dossiers des journaux et des données, avec un bouton « Copier le chemin ».

## Autoriser la caméra et le micro

La première fois que Scout ouvre la caméra ou le micro, le système demande l'autorisation : l'accorder. Où la retrouver : sur Mac, Réglages Système, Confidentialité et sécurité ; sous Windows, Paramètres, Confidentialité et sécurité. Sur Mac, la demande porte le nom de Scout, que l'app soit lancée depuis le Finder, le Dock ou le Launchpad.

## Préparer la voix

Dans le panneau « Voix » de la régie, « Préparer la voix » synthétise une fois les présentations et les phrases fixes de Scout : elles seront ensuite dites sans délai ni dépense. Scout affiche d'abord un devis en crédits, puis attend « Confirmer ». À faire avant le jour de l'animation, une fois les clés enregistrées. Au démarrage de la voix, le panneau rappelle combien d'énoncés restent à préparer : c'est une information, rien n'est dépensé sans « Préparer la voix » puis « Confirmer ».

![Panneau Voix : voix prête](images/regie-voix.png)

Une fois la préparation terminée, le panneau indique « Voix prête » et le nombre d'énoncés en cache. Sur la capture, simulation oblige, la ligne précise qu'aucun crédit réel n'est dépensé.

## Vérifier les voyants

Au repos, en haut de la régie, les voyants doivent être : Hub « connecté », Scout « en veille » (il s'éveille au démarrage de l'animation ; au tout premier lancement, « installation » puis « démarrage »), Caméra « inactive » (elle s'ouvre seule avec « Animation prompts IA » et passe à « active »), Voix « éteinte » ou « à l'écoute », Écrans « connecté » une fois la fenêtre des visiteurs ouverte.

Un voyant rouge ou en losange signale une erreur : voir [Dépannage](Depannage).

## Et ensuite

[Régie](Regie) : démarrer l'animation et choisir un contexte.
