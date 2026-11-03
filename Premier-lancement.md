# Premier lancement

Ce qu'il faut faire une fois, après l'[installation](Installation) : enregistrer les clés, vérifier les périphériques et préparer la voix.

## Ouvrir Scout

Au lancement, une seule fenêtre s'ouvre : la régie, titrée « Scout · régie ». La fenêtre des visiteurs s'ouvre depuis la régie, voir [Écrans spectateurs](Ecrans-spectateurs).

Pour répéter sans robot, caméra ni micro, lancer l'app avec l'option `--simulate` en ligne de commande. La régie affiche alors le badge « Simulation » sous son nom.

## Enregistrer les clés

Au premier lancement, aucune clé n'est enregistrée. La régie le signale par un bandeau, qui ne bloque rien : « Conversation désactivée : ajoutez vos clés dans Réglages ». Cliquer sur le bandeau ou sur « Réglages ».

![Réglages au premier lancement, sans clé](images/reglages-premier-lancement.png)

Dans la section « Clés », deux fournisseurs : OpenAI et ElevenLabs.

1. Coller la clé dans le champ du fournisseur.
2. Cliquer sur « Enregistrer ». Le champ se vide aussitôt : une clé n'est jamais réaffichée.
3. Cliquer sur « Vérifier » : Scout interroge le fournisseur sans rien dépenser. L'état s'affiche à côté du nom : « Vérifiée », « Refusée », « Non vérifiée » ou « Vérification indisponible », suivi de la source de la clé.

Les clés sont rangées dans le trousseau de l'ordinateur (trousseau macOS, gestionnaire d'identifiants de Windows). « Effacer » les retire du trousseau. Si la source affichée est une variable d'environnement ou le fichier de configuration historique, elle garde la priorité : l'effacer dans Réglages ne suffit pas. L'ordre de priorité est : variable d'environnement, trousseau, puis fichier `~/.config/scout/.env` (sous Windows `%USERPROFILE%\.config\scout\.env`).

Ne jamais envoyer une clé dans un message, une issue ou un journal.

À quoi servent les clés : OpenAI fournit les réponses de Scout, ElevenLabs sa voix et l'écoute ; OpenAI sert aussi de repli quand ElevenLabs manque. La clé OpenAI est indispensable à la conversation ; sans clé ElevenLabs, Scout parle et écoute avec OpenAI.

Sur la capture, le texte sous « Clés » parle de simulation : en usage réel, il indique que les clés sont conservées dans le trousseau de l'ordinateur.

## Choisir les périphériques

Toujours dans « Réglages », section « Périphériques » : caméra, microphone, sortie audio. Par défaut, « Choix automatique ». « Actualiser la liste » relit les périphériques branchés sans ouvrir la caméra ni le micro. Un choix s'applique à la prochaine ouverture.

Le robot expose une carte audio « Reachy Mini Audio » et une caméra : s'ils n'apparaissent pas, voir [Dépannage](Depannage).

La section « Robot » donne l'adresse du daemon, son mode et sa version. « Tester la connexion » interroge le daemon sans faire bouger le robot. La section « À propos » donne la version, la révision, et les dossiers des journaux et des données, avec un bouton « Copier le chemin ».

## Autoriser la caméra et le micro

La première fois que Scout ouvre la caméra ou le micro, le système demande l'autorisation : l'accorder. Où la retrouver : sur Mac, Réglages Système, Confidentialité et sécurité ; sous Windows, Paramètres, Confidentialité et sécurité. Sur Mac, la demande porte le nom de Scout, que l'app soit lancée depuis le Finder, le Dock ou le Launchpad.

## Préparer la voix

Dans le panneau « Voix » de la régie, « Préparer la voix » synthétise une fois les présentations et les phrases fixes de Scout : elles seront ensuite dites sans délai ni dépense. Scout affiche d'abord un devis en crédits, puis attend la confirmation. À faire avant le jour de l'animation, une fois les clés enregistrées.

![Panneau Voix : voix prête](images/regie-voix.png)

Une fois la préparation terminée, le panneau indique « Voix prête » et le nombre d'énoncés en cache. Sur la capture, simulation oblige, la ligne précise qu'aucun crédit réel n'est dépensé.

## Vérifier les voyants

Au repos, en haut de la régie, les voyants doivent être : Hub « connecté », Scout « en veille » (il s'éveille au démarrage de l'animation), Caméra « inactive » ou « active » selon la source choisie, Voix « éteinte » ou « à l'écoute », Écrans « connecté » une fois la fenêtre des visiteurs ouverte.

Un voyant rouge ou en losange signale une erreur : voir [Dépannage](Depannage).

## Et ensuite

[Régie](Regie) : démarrer l'animation et choisir un contexte.
