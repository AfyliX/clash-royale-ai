# Feuille de route

Chaque étape liste ce qu'il faut construire et les choix de conception retenus, avec leur raison.

## P0 — Mise en place

- Structure du dépôt Python (`uv`, `ruff`, `pytest`, intégration continue).
- Chaîne Android → PC : `adb` pour les gestes, `scrcpy` pour l'écran, une webcam virtuelle
  (`v4l2loopback`) pour lire les images en direct.
- Deck figé (Hog 2.6) et compte jetable réservé au bot.

## P1 — Lecture de l'écran

- Capture des images et envoi des gestes (poser une carte = un glissé de la main vers la case).
- Calibration de l'écran de combat : emplacements des 4 cartes en main, grille de l'arène.
- Lecture de l'élixir, des cartes en main, des PV des tours, de la phase du jeu et du résultat.
- Un état du jeu suivi dans le temps, avec un affichage de débogage en direct.
- **Sécurité** : avant chaque geste, vérifier que le jeu est bien au premier plan et qu'on est au
  Camp d'entraînement.

## P2 — Données d'apprentissage

**Source principale : des vidéos de joueurs de haut niveau** jouant le même deck. Enregistrer
soi-même des centaines de parties est lent, et le niveau de jeu compte pour l'imitation.

- Chercher les vidéos du deck, garder 720p, découper en parties, redresser chaque partie dans la
  géométrie du téléphone. Vérifier le disque libre avant chaque téléchargement.
- Rejeter les parties inutilisables : mauvais deck, arène cachée par une incrustation (webcam,
  textes), autre cadrage.
- **Lire les actions dans l'image**, sans accès au jeu :
  - *quoi et quand* : la carte qui disparaît de la main, au moment où elle disparaît ;
  - *où* : le jeu affiche brièvement, au point de pose, une étiquette avec le nom de la carte et
    son niveau. Sa position donne la case ;
  - plusieurs étiquettes peuvent se chevaucher ou être coupées par le bord. La largeur du nom de
    chaque carte, apprise sur les poses sans ambiguïté, aide à trancher. On ne garde comme
    position que les poses **sûres** ; les autres servent seulement pour « quoi » et « quand ».
- **Séparer entraînement et validation par vidéo**, et non par partie : deux parties d'une même
  vidéo se ressemblent trop, et le score serait flatteur.
- En complément : ses propres parties au Camp d'entraînement, avec les gestes lus directement sur
  le téléphone (`adb shell getevent`). Les positions sont alors exactes.

## P3 — Détection des unités

- Un petit détecteur qui produit une carte de chaleur des centres d'unités, alliées et adverses.
  C'est plus léger qu'un détecteur à boîtes, et la position suffit.
- Annotation semi-automatique : le détecteur propose, on corrige.
- **Annoter des images de beaucoup de vidéos différentes** : l'apparence change d'une vidéo à
  l'autre (compression, cadrage, skins), et un détecteur appris sur peu de vidéos voit mal les
  autres.

## P4 — Modèle d'imitation

Entrées : les dernières images de l'arène, la carte des unités et l'état (élixir, main, temps).
Deux décisions à chaque instant :

- **« quoi » / « quand »** : ne rien faire, ou jouer une des 4 cartes en main ;
- **« où »** : la case de pose, sachant la carte jouée.

Choix prévus :

- un encodeur par tête : « quand » dépend surtout des unités, « où » aussi de l'image ;
- une tête « où » **spatiale** : elle note chaque case à partir des caractéristiques de l'image
  à cet endroit, au lieu de déduire toutes les cases d'un résumé global ;
- un **a priori par carte** : chaque carte a ses cases habituelles, que le réseau corrige ;
- l'**augmentation miroir** gauche/droite, puisque l'arène est symétrique ;
- une grille qui couvre **toute l'arène pour les sorts**, et seulement notre moitié pour les
  troupes et bâtiments ;
- « rien » est bien plus fréquent que « jouer » : il faut le sous-pondérer, sinon le réseau
  apprend à ne jamais jouer.

Évaluation :

- carte juste quand le joueur joue ; case exacte ; case à une près ;
- moment de la pose avec une tolérance de ±0,5 s (précision, rappel, F1) ;
- plusieurs graines par expérience, et une validation fixe pour comparer les expériences ;
- garder chaque tête à sa meilleure époque.

## P5 — Agent en temps réel

- Rejouer d'abord des parties enregistrées à travers la chaîne complète, hors ligne, pour
  vérifier que le bot en direct décide comme le modèle évalué.
- Boucle en direct : lecture de l'écran → décision → geste, assez rapide pour le jeu.
- Enchaînement automatique des parties au Camp d'entraînement, et banc d'évaluation (victoires,
  PV des tours restants).

## P6 — Amélioration

- **DAgger** : rejouer les parties du bot, corriger ses mauvaises décisions, réentraîner.
- **Renforcement (PPO)** : affiner à partir de la politique d'imitation, au Camp d'entraînement
  uniquement.

## P7 — Optimiseur de deck

- Collecter des parties via l'API officielle Clash Royale.
- Analyse exploratoire, puis un modèle qui prédit la victoire d'un deck contre un autre.
- Recherche génétique du meilleur deck, et un rapport des meilleurs decks.

## Outils transverses

- **Garde thermique** : l'entraînement tourne des heures sur un portable. Un script baisse la
  priorité des tâches du projet et les met en pause quand le processeur ou la carte graphique
  chauffe trop, puis les reprend une fois refroidis.
- **Une seule grosse tâche à la fois** : préparation des données, entraînement et évaluation
  prennent chacun beaucoup de mémoire.
- **Tableau de bord local** : suivi des entraînements, du réseau, des données et de l'état du PC.
- **Journal des améliorations** : chaque changement, avec son effet mesuré.
