# Dépannage

On part du symptôme visible dans la régie. Chaque panne dégrade une seule fonction : la fiche à l'écran reste le dernier recours, voir la fin de la page.

## Robot

| Symptôme | Cause probable | Action |
| --- | --- | --- |
| Voyant « Scout » en « absent » ; le panneau Scout dit « Daemon absent » | Le daemon du robot ne tourne pas (Reachy Mini Control a été quitté), ou deux daemons se gênent | Relancer Reachy Mini Control et le laisser ouvert, ou le daemon en ligne de commande, jamais les deux (ouvrir Reachy Mini Control arrête un daemon déjà lancé). Scout se reconnecte seul en 10 s au plus, sans redémarrage. |
| Robot immobile, voyants verts, bandeau « Scout est en veille » | L'animation n'est pas démarrée | Cliquer sur « Démarrer l'animation ». |
| Robot immobile, bandeau « Arrêt actif » ou « PANIC : contexte gelé » | STOP ou PANIC a été déclenché | Cliquer sur « Réarmer ». Après PANIC, cliquer ensuite sur « Démarrer l'animation ». |
| Robot immobile, aucun bandeau, animation en cours | Robot endormi | Activer le « Mode expert », puis cliquer sur « Réveiller » dans le panneau Scout. |
| Plus rien ne répond | Application bloquée | Cliquer sur PANIC, quitter l'app, la relancer (une dizaine de secondes). Dernier recours : le plan de repli. |

## Cartes et caméra

| Symptôme | Cause probable | Action |
| --- | --- | --- |
| Carte non lue | Carte trop loin, reflet, contre-jour | Rapprocher la carte à 30–50 cm, éviter les reflets ; le panneau Caméra indique par exemple « QR détecté mais petit : approchez ». Sinon « Forcer une fiche » (voir [Régie](Regie)). |
| Écran « Scout ne reconnaît pas cette carte » | QR étranger (badge, adresse quelconque) | Normal : l'écran revient à l'attente. |
| Voyant « Caméra » en erreur ou « sans image » | Caméra occupée ou non autorisée | Mac : Réglages Système, Confidentialité et sécurité, Caméra. PC : Paramètres, Confidentialité et sécurité, Caméra, et fermer Teams, Zoom ou l'app Caméra. Sinon, passer en douchette (source « Aucune »). |
| Caméra « inactive » alors qu'on attend une lecture | La source choisie est « Aucune (douchette ou saisie) » | Mode expert, panneau Caméra : choisir « Caméra du robot » ou « Webcam ». |


## Voix et conversation

| Symptôme | Cause probable | Action |
| --- | --- | --- |
| Bandeau « Conversation désactivée : ajoutez vos clés dans Réglages » | Aucune clé enregistrée | Voir [Premier lancement](Premier-lancement). La fiche et le robot fonctionnent sans conversation. |
| Clé « Refusée » dans Réglages | Clé erronée ou révoquée | La ressaisir avec « Enregistrer », puis « Vérifier ». |
| Clé « Vérification indisponible » | Pas de réseau, ou fournisseur injoignable | Contrôler la connexion, puis « Vérifier ». |
| Pas de voix, ou micro muet | Sortie audio ou micro mal choisis, droit Micro refusé | Choisir « Reachy Mini Audio » dans Réglages, section « Périphériques » ; contrôler le droit Micro du système. En dernier recours, « Arrêter » dans le panneau Voix : la fiche suffit. |
| « Crédits bas : moins de 10 % restants » dans Coûts IA | Crédits ElevenLabs presque épuisés | Choisir le mode « Realtime (secours) » dans le panneau Voix ; il s'applique à la prochaine ouverture de la session de voix. |
| Vidéo absente | Pas de réseau | Normal : la vidéo se masque d'elle-même et la fiche reste. |

## Écrans

| Symptôme | Cause probable | Action |
| --- | --- | --- |
| Voyant « Écrans » en « aucun » | La fenêtre des visiteurs n'est pas ouverte | Panneau « Écrans », bouton « Ouvrir l'écran public ». |
| Écran figé ou noir | Câble, moniteur, liaison avec la régie | Vérifier le câble et le moniteur. L'écran se reconnecte seul ; sinon relancer l'app. |
| Fenêtre des visiteurs sur le mauvais moniteur | Moniteur par défaut (le deuxième, s'il y en a plusieurs) | Fermer la fenêtre des visiteurs. Puis, en mode expert, choisir le moniteur dans le panneau « Écrans » et cliquer sur « Ouvrir l'écran public ». |

## Installation

| Symptôme | Cause probable | Action |
| --- | --- | --- |
| Windows : avertissement SmartScreen | Exécutable non signé | « Informations complémentaires », puis « Exécuter quand même », après vérification de l'empreinte. |
| Windows : Scout ne démarre pas correctement | `ui\`, `contexts\` ou `assets\brand\` absents à côté de `Scout.exe` | Dézipper l'archive complète dans un dossier local. |
| Mac : confirmation d'ouverture | App téléchargée | Normal ; confirmer l'ouverture. Ne pas désactiver Gatekeeper. |

## Journaux et aide

Les journaux sont dans le dossier affiché par « Réglages », section « À propos » (bouton « Copier le chemin ») : sur Mac `~/Library/Application Support/scout/logs/`, sous Windows `%APPDATA%\scout\logs\`. Ne jamais y chercher ni y coller une clé.

En cas de panne pendant une animation, dans l'ordre : forcer la fiche depuis la régie (ou lire les cartes à la douchette), continuer sans vidéo, puis sans voix, puis avec le robot en veille ; en dernier recours, garder les cartes et l'écran seuls.
