# Installation

Scout ne s'installe pas avec un installeur : on dézippe l'archive et on lance l'app.

## Ce qu'il faut

- Mac : macOS 14 ou plus récent, processeur Apple Silicon. Il n'y a pas d'archive pour les Mac Intel.
- PC : Windows 10 (22H2) ou Windows 11, 64 bits, avec le composant Microsoft Edge WebView2 Runtime (déjà présent sur Windows 11).
- Le robot Reachy Mini branché en USB et alimenté. **Reachy Mini Control n'est plus nécessaire** : Scout installe et fait tourner lui-même le pilote du robot (le « daemon »). Si Reachy Mini Control est déjà ouvert, Scout utilise son daemon sans le gérer ; mieux vaut le fermer avant de lancer Scout.
- Pour le **premier lancement**, une connexion Internet et environ 3 Go libres : Scout télécharge le pilote du robot (jusqu'à 450 Mo sur Mac, environ 235 Mo sur PC) et l'installe dans son dossier de données (environ 1,4 Go). Mesuré sur un Mac Apple Silicon le 04/11 : environ 5 minutes (téléchargement, puis préparation des modules audio et vidéo). Ensuite, le pilote démarre sans réseau.
- Une connexion Internet pour la conversation, la voix et la vidéo des fiches. Sans réseau, la vidéo est masquée et la fiche reste affichée.

## Télécharger

Ouvrir la page « Releases » du dépôt GitHub et télécharger, pour la version voulue :

- `Scout-macos-arm64-<sha7>.zip` pour un Mac ;
- `Scout-windows-x64-<sha7>.zip` pour un PC ;
- `SHA256SUMS.txt`, la liste des empreintes des deux archives.

`<sha7>` désigne les 7 premiers caractères de l'identifiant Git de la version ; le nom exact des fichiers figure sur la page de la release.

## Provenance

Télécharger uniquement depuis la page « Releases » du dépôt, ou depuis le lien transmis par l’équipe technique. L'empreinte de chaque archive est vérifiée par l'équipe technique avant publication : l'opérateur n'a aucune commande à taper.

> Réservé à l'équipe technique : `SHA256SUMS.txt` donne l'empreinte SHA-256 de chaque archive (Mac : `shasum -a 256 -c`, Windows : `Get-FileHash`).

## Installer sur Mac

1. Dézipper l'archive : on obtient `Scout.app`.
2. Glisser `Scout.app` dans le dossier Applications.
3. Ouvrir Scout. L'app est signée Developer ID et notarisée par Apple : aucun contournement n'est nécessaire. macOS peut demander de confirmer l'ouverture d'une app téléchargée.
4. Au premier usage de la caméra et du micro, macOS demande l'autorisation : l'accorder à Scout. Pour revenir dessus plus tard : Réglages Système, Confidentialité et sécurité, Caméra ou Micro.

Ne pas désactiver Gatekeeper.

## Installer sur Windows

1. Dézipper **tout** le contenu de l'archive dans un dossier local (pas sur un partage réseau). Le dossier contient `Scout.exe`, `ui\`, `contexts\` et `assets\brand\` : ils doivent rester ensemble.
2. Lancer `Scout.exe`.
3. L'exécutable n'est pas signé : au premier lancement, SmartScreen affiche un avertissement. Cliquer sur « Informations complémentaires », puis sur « Exécuter quand même ».
4. Autoriser l'accès à la caméra et au micro si besoin : Paramètres, Confidentialité et sécurité, Caméra puis Microphone, y compris pour les applications de bureau. Une seule application peut tenir la caméra à la fois : fermer Teams, Zoom ou l'app Caméra.

Ne pas distribuer `Scout.exe` seul : sans les dossiers à côté, il est inutilisable.

## Mettre à jour

Remplacer `Scout.app` (Mac) ou le dossier complet (PC) par le contenu de la nouvelle archive. Les clés (trousseau du système) et les réglages (dossier de données) sont rangés hors de l'app et restent en place. Sur Mac, macOS peut demander une fois d'autoriser Scout à lire son trousseau : choisir « Toujours autoriser ».

## Et ensuite

[Premier lancement](Premier-lancement) : enregistrer les clés et vérifier les voyants.
