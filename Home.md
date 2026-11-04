# Scout

Scout pilote le robot Reachy Mini de thecamp. L'opérateur travaille dans la régie (fenêtre ADMIN) ; les visiteurs voient les écrans spectateurs, synchronisés avec la régie. L'app est portable : macOS (Apple Silicon) et Windows (x64).

![La régie ADMIN pendant une animation](images/regie-animation.png)

Le contexte joué pour l'instant est « Animation prompts IA ». Le visiteur montre une carte à QR code au robot, l'écran affiche la fiche (titre, quelques phrases, QR code et adresse training.thecamp.fr), le robot réagit, puis converse sur le sujet. Sans scan pendant 45 s, l'écran revient à l'attente.

## Par où commencer

- [Installation](Installation) : télécharger, vérifier et installer Scout sur Mac ou sur PC.
- [Premier lancement](Premier-lancement) : clés, périphériques, voix, voyants à vérifier.
- [Régie](Regie) : démarrer l'animation, forcer une fiche, STOP et PANIC.
- [Écrans spectateurs](Ecrans-spectateurs) : ce que voient les visiteurs, et comment placer l'écran.
- [Dépannage](Depannage) : symptôme, cause probable, action.

## Le jour de l'animation, en bref

1. Brancher le robot en USB (port direct) et son alimentation ; rien devant la tête.
2. Lancer Scout : il démarre lui-même le pilote du robot (Reachy Mini Control n'est plus nécessaire ; s'il est ouvert, Scout utilise son pilote).
3. Attendre le voyant « Scout » en « en veille ». La régie s'ouvre sur l'écran de l'opérateur ; avec un deuxième moniteur, l'écran des visiteurs s'ouvre seul dessus, sinon panneau « Écrans », « Ouvrir l'écran public ».
4. Contrôler les voyants de la régie, puis cliquer sur « Démarrer l'animation » : Scout passe sur « Animation prompts IA » et la caméra s'ouvre.
5. Garder STOP (Espace) et PANIC (Échap) en tête : voir [Régie](Regie).

## Versions

Les archives de chaque version et leurs notes sont sur la page « Releases » du dépôt.

Les captures de ce wiki ont été prises en simulation : le badge « Simulation » apparaît dans la régie, et aucun robot n'était branché.
