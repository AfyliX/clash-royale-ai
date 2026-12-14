# Clash Royale AI

Projet : une IA (réseau de neurones) qui apprend à jouer à Clash Royale en imitant des joueurs,
puis en s'améliorant seule. En parallèle : un optimiseur qui cherche le meilleur deck à partir
des données de l'API officielle.

> ⚠️ **Règles du projet**
> - Le bot joue **uniquement au Camp d'entraînement** (contre l'IA du jeu), sur un **compte jetable**.
>   L'automatisation est contraire aux conditions d'utilisation de Supercell : on ne joue jamais
>   contre de vrais joueurs.
> - Le bot ne voit que **l'écran**, comme un humain : pas de modification de l'application, pas de
>   lecture de la mémoire ni du trafic réseau du jeu.
> - Les vidéos de joueurs utilisées pour l'apprentissage restent **privées** : elles ne sont jamais
>   publiées ni partagées.

## Principe

```
téléphone ──scrcpy──► PC : lecture de l'écran ─► réseau de neurones ─► action
    ▲                                                                  │
    └─────────────────── adb swipe (poser une carte) ◄─────────────────┘
```

1. **Apprendre par l'exemple** : des parties de bons joueurs, d'un même deck, d'où l'on extrait
   à chaque instant ce que le joueur voit et ce qu'il fait (quelle carte, où, quand).
2. **Imiter** : un réseau apprend à reproduire ces décisions.
3. **S'améliorer** : le bot joue seul au Camp d'entraînement, on corrige ses erreurs (DAgger),
   puis on l'affine par renforcement.

Deck visé : **Hog 2.6** (Chevaucheur, Mousquetaire, Golem de glace, Canon, Boule de feu, Bûche,
Esprit de glace, Squelettes). C'est un deck rapide et très joué, avec beaucoup de parties disponibles.

## Deux projets

| Projet | Étapes | Charge |
|---|---|---|
| **A — Bot par imitation** | P0 à P5 (sauf enchaînement et banc) : chaîne téléphone ↔ PC, lecture de l'écran, données, détection des unités, réseau par imitation, agent qui joue une partie complète au Camp d'entraînement | ~31,5 jours |
| **B — Amélioration et optimiseur de deck** | Enchaînement des parties et banc d'évaluation, DAgger, renforcement (PPO) ; optimiseur de deck (API officielle, prédiction de victoire, recherche génétique) | ~22,5 jours |

B s'appuie sur le bot de A ; sa partie « optimiseur de deck » est indépendante et peut avancer en
parallèle.

**Critères de réussite**, du plus simple au plus ambitieux :

1. le bot joue seul une partie complète au Camp d'entraînement ;
2. sur des parties de test, ses poses correspondent à celles du joueur imité (bonne carte, case à
   une près, moment à ±0,5 s), mesuré à chaque itération ;
3. il gagne au moins une partie contre l'IA du Camp d'entraînement (projet A), puis améliore son
   taux de victoire (projet B).

L'adversaire est toujours l'IA du Camp d'entraînement : son niveau ne dépend pas de celui du
compte, et le bot n'affronte jamais de vrais joueurs.

## Plan

La feuille de route détaillée, avec les choix de conception et leurs raisons :
[docs/roadmap.md](docs/roadmap.md).

| Étape | Contenu | Projet |
|---|---|---|
| P0 | Mise en place : chaîne Android → PC, deck, compte jetable | A |
| P1 | Lecture de l'écran : élixir, cartes en main, PV des tours, phase du jeu | A |
| P2 | Données : parties de joueurs tirées de vidéos, actions lues dans l'image | A |
| P3 | Détection des unités sur le terrain | A |
| P4 | Modèle d'imitation : quoi jouer, quand et où | A |
| P5 | Agent en temps réel au Camp d'entraînement | A (B : enchaînement, banc) |
| P6 | Amélioration : DAgger, puis renforcement | B |
| P7 | Optimiseur de deck (API officielle) | B |

Suivi des tâches : [GitHub Project « Clash Royale AI »](https://github.com/users/AfyliX/projects/14)
(vues « Projet A » et « Projet B », jours par ticket).

## Matériel prévu

- Un téléphone Android relié en USB (débogage activé)
- Un PC Linux avec une carte graphique NVIDIA
- Python géré avec `uv`
