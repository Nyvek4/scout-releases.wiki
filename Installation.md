# Installation

Scout ne s'installe pas avec un installeur : on dézippe l'archive et on lance l'app.

## Ce qu'il faut

- Mac : macOS 13 ou plus récent, processeur Apple Silicon. Il n'y a pas d'archive pour les Mac Intel.
- PC : Windows 10 (22H2) ou Windows 11, 64 bits, avec le composant Microsoft Edge WebView2 Runtime (déjà présent sur Windows 11).
- Le robot Reachy Mini branché en USB, avec son daemon : Reachy Mini Control ou le daemon en ligne de commande. Un seul des deux, jamais les deux. Reachy Mini Control reste ouvert (fenêtre réduite) pendant toute l'animation : le quitter arrête le daemon et Scout perd le robot.
- Une connexion Internet pour la conversation, la voix et la vidéo des fiches. Sans réseau, la vidéo est masquée et la fiche reste affichée.

## Télécharger

Ouvrir la page « Releases » du dépôt GitHub et télécharger, pour la version voulue :

- `Scout-macos-arm64-<sha7>.zip` pour un Mac ;
- `Scout-windows-x64-<sha7>.zip` pour un PC ;
- `SHA256SUMS.txt`, la liste des empreintes des deux archives.

`<sha7>` désigne les 7 premiers caractères de l'identifiant Git de la version ; le nom exact des fichiers figure sur la page de la release.

## Vérifier l'empreinte

Placer l'archive et `SHA256SUMS.txt` dans le même dossier.

Sur Mac, dans le Terminal :

```sh
grep macos SHA256SUMS.txt | shasum -a 256 -c -
```

La réponse attendue se termine par `OK`.

Sous Windows, dans PowerShell :

```powershell
Get-FileHash .\Scout-windows-x64-<sha7>.zip -Algorithm SHA256
```

Comparer la valeur affichée à la ligne `Scout-windows-x64-…` de `SHA256SUMS.txt`. Si elles diffèrent, ne pas lancer l'app et retélécharger l'archive.

## Installer sur Mac

1. Dézipper l'archive : on obtient `Scout.app`.
2. Glisser `Scout.app` dans le dossier Applications.
3. Ouvrir Scout. L'app est signée Developer ID et notarisée par Apple : aucun contournement n'est nécessaire. macOS peut demander de confirmer l'ouverture d'une app téléchargée.
4. Au premier usage de la caméra et du micro, macOS demande l'autorisation : l'accorder à Scout. Pour revenir dessus plus tard : Réglages Système, Confidentialité et sécurité, Caméra ou Micro.

Ne pas désactiver Gatekeeper.

## Installer sur Windows

1. Dézipper **tout** le contenu de l'archive dans un dossier local (pas sur un partage réseau). Le dossier contient `Scout.exe`, `ui\`, `contexts\` et `assets\brand\` : ils doivent rester ensemble.
2. Lancer `Scout.exe`.
3. L'exécutable n'est pas signé : au premier lancement, SmartScreen affiche un avertissement. Cliquer sur « Informations complémentaires », puis sur « Exécuter quand même », après avoir vérifié l'empreinte.
4. Autoriser l'accès à la caméra et au micro si besoin : Paramètres, Confidentialité et sécurité, Caméra puis Microphone, y compris pour les applications de bureau. Une seule application peut tenir la caméra à la fois : fermer Teams, Zoom ou l'app Caméra.

Ne pas distribuer `Scout.exe` seul : sans les dossiers à côté, il est inutilisable.

## Mettre à jour

Remplacer `Scout.app` (Mac) ou le dossier complet (PC) par le contenu de la nouvelle archive. Les clés (trousseau du système) et les réglages (dossier de données) sont rangés hors de l'app et restent en place. Sur Mac, macOS peut demander une fois d'autoriser Scout à lire son trousseau : choisir « Toujours autoriser ».

## Et ensuite

[Premier lancement](Premier-lancement) : enregistrer les clés et vérifier les voyants.
