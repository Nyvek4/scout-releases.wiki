# Écrans spectateurs

L'écran spectateur est la fenêtre que voient les visiteurs. Il est synchronisé avec la régie : l'opérateur n'y touche pas. Cette page explique comment l'ouvrir et ce qu'il affiche.

## Ouvrir et placer l'écran

Au premier lancement, seule la régie est ouverte. Pour ouvrir l'écran des visiteurs :

1. Brancher le moniteur des visiteurs et l'étendre au lieu de dupliquer l'écran de l'opérateur. Sous Windows : Paramètres, Affichage, « Étendre ces affichages ».
2. Dans la régie, descendre jusqu'au panneau « Écrans » (bas de la colonne de droite) et cliquer sur « Ouvrir l'écran public ». Le voyant « Écrans » de la barre du haut passe à « connecté ».

Avec plusieurs moniteurs, l'écran s'ouvre en plein écran sur le deuxième moniteur. Avec un seul, il s'ouvre dans une fenêtre. En mode expert, le panneau permet de choisir l'identifiant de l'écran et le moniteur. Scout se souvient de l'écran ouvert et le rouvre au lancement suivant.

Pendant l'animation, désactiver la mise en veille et l'économiseur d'écran de la machine (sous Windows : Paramètres, Alimentation).

## Veille

![Écran de veille](images/ecran-veille.png)

Quand le contexte « Veille » est actif : le logo thecamp, deux yeux fermés, « Scout se repose » et l'heure.

## Attente : le mur des cartes

![Écran d'attente, aucune carte scannée](images/ecran-attente.png)

Quand l'animation « Animation prompts IA » attend un visiteur : « Présentez une carte à Scout » et le mur des 35 cartes, numérotées et titrées. Trois points indiquent le niveau : niveau 1, outils bureautiques (cartes 01 à 11), niveau 2, productivité (12 à 21), niveau 3, usages métiers (22 à 35). Le badge « Scout vous écoute » apparaît quand la voix est à l'écoute.

![Mur avec cinq cartes déjà scannées](images/ecran-mur.png)

Une carte déjà scannée est cochée et teintée en lavande. Les coches sont remises à zéro à chaque entrée dans le contexte.

## Fiche d'une carte

![Fiche de la carte 07](images/ecran-fiche.png)

Au scan d'une carte reconnue, le robot réagit et la fiche se retourne : niveau, titre, quelques phrases, outils concernés, numéro de la carte, QR code avec l'adresse training.thecamp.fr. Le badge « Scout parle » s'affiche pendant que le robot présente la carte. Sans nouveau scan pendant 45 s, l'écran revient à l'attente (le minuteur est suspendu pendant une vidéo).

## Conversation

![Question du visiteur et réponse de Scout](images/ecran-dialogue.png)

Quand le visiteur pose une question, elle apparaît entre guillemets, avec la réponse de Scout dans une bulle, à la place des phrases de la fiche.

## Vidéo

Depuis la régie, « Lancer la vidéo » affiche la vidéo de la fiche à la place du texte. Le visiteur peut aussi la demander à voix haute. La vidéo est muette (lecture automatique) ; Scout se tait quand elle démarre.

## Carte inconnue

![Carte non reconnue](images/ecran-inconnue.png)

Un QR code qui n'est pas celui d'une des 35 cartes (badge, adresse quelconque) donne l'écran « Scout ne reconnaît pas cette carte ». C'est normal : l'écran revient ensuite à l'attente.

## Si l'écran se fige

L'écran garde la dernière vue si la liaison avec la régie est coupée, puis affiche « Reconnexion… » et se reconnecte seul. S'il reste figé ou noir, vérifier le câble et le moniteur ; en dernier recours, relancer l'app. Voir [Dépannage](Depannage).
