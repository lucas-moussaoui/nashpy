# Nashy

Exploration de [Nashpy](https://nashpy.readthedocs.io/en/stable/) (théorie des jeux en Python) — CMI17, M2 Semestre 1.

## Branches (dans l'ordre de la présentation)

Une branche par partie. La présentation alterne entre les deux membres du groupe.

| Partie | Branche | Sujet | Qui |
|---|---|---|---|
| 01 | `normal-form` | Jeux sous forme normale | Ilias |
| 02 | `best-response` | Best response | Lucas |
| 03 | `dilemme-du-prisonnier` | Dilemme du prisonnier | Ilias |
| 04 | `pierre-feuille-ciseaux` | Pierre-feuille-ciseaux | Lucas |
| 05 | `repeated-game` | Jeux répétés | Ilias |
| 06 | `fictitious-play` | Fictitious play | Lucas |

Chaque partie a deux slides : **Explication** (la théorie) puis **Démonstration** (le notebook lancé en direct).

## Installation

Python 3.12. Créer un environnement virtuel puis installer les dépendances (mêmes versions pour tout le monde) :

```bash
python -m venv .venv
```

Activer l'environnement :

- Windows : `.venv\Scripts\activate`
- macOS / Linux : `source .venv/bin/activate`

Puis :

```bash
pip install -r requirements.txt
```

Le dossier `.venv/` reste en local (il est dans le `.gitignore`).

## Organisation du travail : un dossier par branche

Pour ne jamais commiter sur la mauvaise branche, chaque partie est ouverte dans son propre dossier avec `git worktree`. Depuis le dossier du dépôt (sur `main`) :

```bash
git fetch origin
git worktree add ../normal-form normal-form
git worktree add ../dilemme-du-prisonnier dilemme-du-prisonnier
git worktree add ../repeated-game repeated-game
```

Chaque dossier créé est directement sur sa branche : tout ce qui y est commité part sur la bonne branche. Un seul `.venv` peut être partagé par tous les dossiers (par exemple dans le dossier parent).

Les fichiers de `main` (ce README, `requirements.txt`) ne sont pas dans les branches de partie. Pour les récupérer dans une branche : `git merge main`.

## Méthode des démos (à reproduire pour chaque partie)

Les parties 02, 04 et 06 sont déjà faites sur ce modèle : voir `best-response/best-response.ipynb`, `pierre-feuille-ciseaux/pierre-feuille-ciseaux.ipynb` et `fictitious-play/fictitious-play.ipynb` sur leurs branches.

### Fichiers attendus dans chaque branche

- `<branche>.ipynb` : le notebook de démo, **enregistré avec ses résultats** (pré-exécuté).
- `graphique-<branche>.png` : le graphique principal exporté en image, à glisser sur la slide Démonstration.

### Structure du notebook

1. **Intro (texte)** : l'idée en deux phrases, puis un exemple concret avec sa table de gains (premier chiffre pour le joueur ligne, second pour le joueur colonne).
2. **Importer** : `import nashpy as nash` et `import numpy as np`.
3. **Créer le jeu** : matrices `A` (gains du joueur ligne) et `B` (gains du joueur colonne), puis `jeu = nash.Game(A, B)`. Pour un jeu à somme nulle, `nash.Game(A)` suffit.
4. **Stratégies** : des vecteurs de probabilités, par exemple `np.array([1, 0])` pour 100 % de la première action.
5. **Analyse propre à la partie** : `is_best_response`, `support_enumeration`, `fictitious_play`, etc., avec des `print` lisibles.
6. **Visualisation** : un graphique matplotlib construit par une fonction `figure_...(..., fond="white")` qui renvoie la figure, affiché une fois en statique.
7. **Curseur** : la même fonction branchée sur `ipywidgets.interact` avec un `FloatSlider` ou un `IntSlider`, pour faire varier un paramètre en direct.
8. **Ce qu'il faut retenir (texte)** : 3 ou 4 points, qui servent aussi pour la slide Explication.

Chaque cellule de code est précédée d'une courte cellule de texte qui dit ce qu'elle fait. Tout le texte est en français.

Exemples choisis pour éviter les doublons entre parties : 02 chasse au cerf (deux équilibres purs et un mixte), 04 pierre-feuille-ciseaux (aucun équilibre pur, mixte à 1/3), 06 fictitious play sur pierre-feuille-ciseaux puis sur la chasse au cerf.

### Style des graphiques (identique dans toutes les parties)

- Couleurs des séries, dans cet ordre : `#299E8F` (vert d'eau), `#3D5A99` (bleu), `#C8701E` (orange).
- Textes : `#1C2945` pour les titres, `#5A6478` pour les axes et annotations. Grille horizontale légère `#E3E6EE`, pas de bordure en haut ni à droite.
- Taille `figsize=(8, 4.5)`, titre aligné à gauche qui donne la conclusion (par exemple "ma meilleure réponse : Lièvre").
- Une légende dès qu'il y a au moins deux séries, et des valeurs écrites directement sur le graphique quand c'est utile.
- Pour l'image de la slide, le fond est `#F0F2F7` (le même gris-bleu que les slides).

### Pré-exécuter le notebook et exporter l'image

Pour éviter les effets démo, le notebook est enregistré avec tous ses résultats. Dans VS Code : **Run All**, puis `Ctrl + S`. Ou en ligne de commande :

```bash
pip install nbconvert
jupyter nbconvert --to notebook --execute --inplace <branche>.ipynb
```

Image pour la slide, après avoir exécuté les cellules du notebook :

```python
fig = figure_...(..., fond="#F0F2F7")
fig.savefig("graphique-<branche>.png", dpi=200, facecolor="#F0F2F7")
```

S'il y a du hasard (par exemple `fictitious_play`, qui départage les égalités au hasard), fixer `np.random.seed(0)` pour avoir toujours le même résultat.

### Pendant la présentation

- Juste avant de présenter : choisir le kernel `.venv`, puis **Run All**. Un kernel qui redémarre a tout oublié : sans ça, on obtient `NameError: name 'np' is not defined`.
- Lancer les cellules une par une avec `Shift + Entrée`. Le curseur ne bouge qu'une fois sa cellule relancée.
- Si quelque chose plante, les résultats enregistrés restent affichés, et l'image est sur la slide.

## Conventions Git

- Commits en français, au nom de leur auteur uniquement : pas de ligne `Co-Authored-By` ni de mention d'un outil d'IA.
- Chaque partie reste sur sa branche. `main` ne contient que ce qui est commun (README, `requirements.txt`).
teststts
