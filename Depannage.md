# Dépannage

On part du symptôme visible dans la régie. Chaque panne dégrade une seule fonction : la fiche à l'écran reste le dernier recours, voir la fin de la page.

## Robot

| Symptôme | Cause probable | Action |
| --- | --- | --- |
| Voyant « Scout » en « installation » | Premier lancement : Scout installe le pilote du robot | Attendre (environ 5 minutes la première fois, Internet requis). Voir [Premier lancement](Premier-lancement). |
| Voyant « Scout » en « sans Internet » | Installation du pilote sans réseau | Rétablir la connexion : Scout réessaie seul toutes les 30 s. |
| Voyant « Scout » en « installation en échec » | Disque plein ou fichier téléchargé invalide | Lire le panneau Scout ; libérer environ 3 Go, puis mode expert, « Réessayer l'installation ». |
| Voyant « Scout » en « débranché » ; panneau « Robot débranché » | Câble USB du robot débranché ou mal enfoncé | Rebrancher le câble USB (port direct). Scout relance seul le pilote ; le robot ne bouge pas tant que l'opérateur n'a rien demandé. |
| Voyant « Scout » en « sans réponse » | Câble branché mais moteurs muets : alimentation du robot coupée | Brancher et allumer l'alimentation du robot. Scout réessaie seul (5, 10 puis 30 s). |
| Bandeau « Scout est de retour » pendant l'animation | Le robot a été reconnecté (câble, redémarrage du pilote) | Vérifier que rien ne gêne la tête, puis cliquer sur « Reprendre les mouvements ». Voix et écrans ont continué. |
| Voyant « Scout » en « redémarrage » ou « absent » | Le pilote s'est arrêté (plantage, ou Reachy Mini Control l'a fermé) | Attendre quelques secondes : Scout le relance avec un délai croissant. Si Reachy Mini Control est ouvert, Scout utilise son daemon. |
| Voyant « Scout » en « port occupé » | Une autre application occupe le port 8000 | Fermer cette application, ou passer en daemon externe (voir [Premier lancement](Premier-lancement)). |
| Voyant « Scout » en « daemon externe absent » | Mode « daemon externe » choisi et Reachy Mini Control fermé | Lancer Reachy Mini Control, ou repasser en daemon géré par Scout. |
| Pilote bloqué malgré tout | Pilote dans un état incohérent | Mode expert, panneau Scout, « Redémarrer le pilote du robot » (le robot se met en veille, puis environ 8 s). Après STOP ou PANIC, réarmer d'abord. |
| Robot immobile, voyants verts, bandeau « Scout est en veille » | L'animation n'est pas démarrée, ou le contexte « Veille » est actif | Cliquer sur « Démarrer l'animation » (depuis la Veille, il passe sur « Animation prompts IA »). |
| Robot immobile, bandeau « Arrêt actif » ou « PANIC : contexte gelé » | STOP ou PANIC a été déclenché | Cliquer sur « Réarmer ». Après PANIC, cliquer ensuite sur « Démarrer l'animation ». |
| Robot immobile, aucun bandeau, animation en cours | Robot endormi | Activer le « Mode expert », puis cliquer sur « Réveiller » dans le panneau Scout. |
| Plus rien ne répond | Application bloquée | Cliquer sur PANIC, quitter l'app, la relancer (une dizaine de secondes). Dernier recours : le plan de repli. |

## Cartes et caméra

| Symptôme | Cause probable | Action |
| --- | --- | --- |
| Carte non lue | Carte trop loin, reflet, contre-jour | Rapprocher la carte à 30–50 cm, éviter les reflets ; le panneau Caméra indique par exemple « QR détecté mais petit : approchez ». Sinon « Forcer une fiche » (voir [Régie](Regie)). |
| Écran « Scout ne reconnaît pas cette carte » | QR étranger (badge, adresse quelconque) | Normal : l'écran revient à l'attente. |
| Voyant « Caméra » en erreur ou « sans image » | Caméra occupée ou non autorisée | Mac : Réglages Système, Confidentialité et sécurité, Caméra. PC : Paramètres, Confidentialité et sécurité, Caméra, et fermer Teams, Zoom ou l'app Caméra. Sinon, passer en douchette (source « Aucune »). |
| Caméra « inactive » alors qu'on attend une lecture | Contexte « Veille » actif, ou source passée à « Aucune (douchette ou saisie) » | Cliquer sur « Démarrer l'animation » ; sinon mode expert, panneau Caméra : choisir « Caméra du robot » ou « Webcam ». |


## Voix et conversation

| Symptôme | Cause probable | Action |
| --- | --- | --- |
| Bandeau « Conversation désactivée : ajoutez vos clés dans Réglages » (ou « … la clé OpenAI … ») | Clé OpenAI absente : elle est indispensable à la conversation | Voir [Premier lancement](Premier-lancement). La fiche et le robot fonctionnent sans conversation. |
| Bandeau « Clé … refusée », ou clé « Refusée » dans Réglages | Clé erronée ou révoquée | La ressaisir avec « Enregistrer », puis « Vérifier » ; si la voix tourne, panneau Voix, « Arrêter » puis « Démarrer ». |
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
| Windows : avertissement SmartScreen | Exécutable non signé | « Informations complémentaires », puis « Exécuter quand même ». |
| Windows : Scout ne démarre pas correctement | `ui\`, `contexts\` ou `assets\brand\` absents à côté de `Scout.exe` | Dézipper l'archive complète dans un dossier local. |
| Mac : confirmation d'ouverture | App téléchargée | Normal ; confirmer l'ouverture. Ne pas désactiver Gatekeeper. |
| Pilote du robot à réinstaller de zéro | Dossier du pilote abîmé | Quitter Scout, supprimer le dossier `robot-runtime` (Mac `~/Library/Application Support/scout/robot-runtime`, PC `%LOCALAPPDATA%\scout\robot-runtime`), relancer Scout avec Internet. |

## Journaux et aide

Les journaux sont dans le dossier affiché par « Réglages », section « À propos » (bouton « Copier le chemin ») : sur Mac `~/Library/Application Support/scout/logs/`, sous Windows `%APPDATA%\scout\logs\`. Les lignes du pilote du robot y portent la cible `scout::daemon`. Ne jamais y chercher ni y coller une clé.

En cas de panne pendant une animation, dans l'ordre : forcer la fiche depuis la régie (ou lire les cartes à la douchette), continuer sans vidéo, puis sans voix, puis avec le robot en veille ; en dernier recours, garder les cartes et l'écran seuls.
