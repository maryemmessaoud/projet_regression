# Régression et traitement des données manquantes

Ce projet mesure l'effet de différents mécanismes et taux de valeurs manquantes sur un modèle de régression, puis compare plusieurs méthodes d'imputation. Un bonus utilise Optuna pour optimiser l'imputation dans le scénario le plus difficile étudié : MNAR à 70 %.

## Objectifs

- Préparer un jeu de données et conserver une séparation fixe entre entraînement, validation et test.
- Optimiser des hyperparamètres du réseau de neurones avec Optuna
- Générer des valeurs manquantes selon les mécanismes MCAR, MAR et MNAR.
- Comparer la suppression des lignes incomplètes, les imputations simples, KNN et l'imputation itérative.
- Évaluer un réseau de neurones avec les métriques MAE, MSE, RMSE et R².
- Dans le scénario MNAR 70 %, optimiser la stratégie d'imputation.

## Données et protocole

Le projet utilise le jeu de données **California Housing** : 20 640 observations, huit variables explicatives et la cible `MedHouseVal`. Les séparations préparées sont :

| Fichier | Part | Utilisation |
|---|---:|---|
| [`data/splits/train.csv`](data/splits/train.csv) | 70 % | Entraînement et génération des versions avec données manquantes |
| [`data/splits/val.csv`](data/splits/val.csv) | 15 % | Validation, sélection des hyperparamètres et EarlyStopping |
| [`data/splits/test.csv`](data/splits/test.csv) | 15 % | Évaluation finale, gardée à l'écart de l'optimisation |

Les mécanismes testés sont MCAR (*Missing Completely At Random*), MAR (*Missing At Random*) et MNAR (*Missing Not At Random*), aux taux de 10 %, 20 %, 30 %, 50 % et 70 %. Six traitements sont comparés : `deletion`, `mean`, `median`, `most_frequent`, `knn` et `iterative`.

Le tableau principal comprend **90 combinaisons** (3 mécanismes × 5 taux × 6 méthodes) : **89 évaluables** et **1 non évaluable**, car la suppression des lignes dans le scénario MCAR à 70 % ne laisse pas assez d'observations pour entraîner le modèle.

## Parcours des notebooks

Exécuter les notebooks dans cet ordre, depuis la racine du dépôt ou depuis Jupyter :

1. [`notebooks/01_preparation_data copy.ipynb`](notebooks/01_preparation_data%20copy.ipynb) — prépare les données et crée les séparations train/validation/test.
2. [`notebooks/02_optimisation_optuna.ipynb`](notebooks/02_optimisation_optuna.ipynb) — recherche les hyperparamètres du réseau de neurones avec Optuna.
3. [`notebooks/03_experiences_valeurs_manquantes.ipynb`](notebooks/03_experiences_valeurs_manquantes.ipynb) — génère les scénarios, applique les imputations et entraîne/évalue le réseau.
4. [`notebooks/04_analyse_resultats.ipynb`](notebooks/04_analyse_resultats.ipynb) — compare et visualise les résultats expérimentaux.
5. [`notebooks/05_bonus_optimisation_mnar70.ipynb`](notebooks/05_bonus_optimisation_mnar70.ipynb) — optimise l'imputation pour MNAR 70 % et effectue une évaluation finale sur le test.

Les notebooks utilisent les fichiers déjà présents dans `data/` et écrivent leurs résultats dans `data/results/`. Les étapes amont doivent être exécutées avant les notebooks qui dépendent de leurs fichiers de sortie.

## Résultats principaux enregistrés

### Expériences principales

- [`data/results/baseline_neural_network.csv`](data/results/baseline_neural_network.csv) — performance de référence sur les données sans valeurs manquantes.
- [`data/results/best_hyperparams.json`](data/results/best_hyperparams.json) — meilleure configuration du réseau et paramètres d'entraînement sélectionnés par Optuna.
- [`data/results/optuna_trials.csv`](data/results/optuna_trials.csv) — résultats des essais Optuna pour le réseau.
- [`data/results/evaluation_90_neural_network.csv`](data/results/evaluation_90_neural_network.csv) — métriques pour les 90 combinaisons de mécanisme, taux et méthode.

### Bonus MNAR 70 %

- [`data/results/optuna_imputation_mnar70_trials.csv`](data/results/optuna_imputation_mnar70_trials.csv) — historique des essais d'optimisation de l'imputation.
- [`data/results/best_imputation_mnar70.json`](data/results/best_imputation_mnar70.json) — meilleure stratégie et métriques obtenues sur le test.
- [`data/results/bonus_mnar70_comparaison.csv`](data/results/bonus_mnar70_comparaison.csv) — comparaison avec les méthodes par défaut et la baseline.

La configuration retenue est une imputation par la **médiane avec indicateurs de valeurs manquantes**. Elle atteint un R² de **0,543** sur le test, contre **0,481** pour la meilleure méthode par défaut (moyenne), soit un gain de 0,063 point de R². La baseline sans valeurs manquantes reste supérieure, avec un R² de **0,824**. La MAE de l'imputation optimisée (0,614) est toutefois légèrement supérieure à celle de la moyenne (0,588) : l'amélioration du R² ne signifie donc pas que toutes les métriques progressent.

## Organisation des fichiers

```text
.
├── .gitignore
├── README.md
├── requirements.txt
├── Capture d'écran 2026-11-30 140502.png
├── data/
│   ├── dataset_original.csv
│   ├── splits/
│   │   ├── train.csv
│   │   ├── val.csv
│   │   └── test.csv
│   ├── train_missing/
│   │   ├── MCAR/MCAR_{10,20,30,50,70}.csv
│   │   ├── MAR/MAR_{10,20,30,50,70}.csv
│   │   └── MNAR/MNAR_{10,20,30,50,70}.csv
│   ├── imputed_train/
│   │   ├── MCAR/MCAR_{taux}_{deletion,mean,median,most_frequent,knn,iterative}.csv
│   │   ├── MAR/MAR_{taux}_{deletion,mean,median,most_frequent,knn,iterative}.csv
│   │   └── MNAR/MNAR_{taux}_{deletion,mean,median,most_frequent,knn,iterative}.csv
│   └── results/
│       ├── baseline_neural_network.csv
│       ├── best_hyperparams.json
│       ├── best_imputation_mnar70.json
│       ├── bonus_mnar70_comparaison.csv
│       ├── evaluation_90_neural_network.csv
│       ├── optuna_imputation_mnar70_trials.csv
│       ├── optuna_trials.csv
│       └── figures/
│           ├── bonus_mnar70_comparaison.png
│           ├── bonus_optuna_historique.png
│           ├── bonus_optuna_importance.png
│           ├── boxplots_r2.png
│           ├── heatmap_r2.png
│           ├── interaction_methode_mecanisme_taux.png
│           └── r2_par_taux.png
└── notebooks/
    ├── 01_preparation_data copy.ipynb
    ├── 02_optimisation_optuna.ipynb
    ├── 03_experiences_valeurs_manquantes.ipynb
    ├── 04_analyse_resultats.ipynb
    └── 05_bonus_optimisation_mnar70.ipynb
```

Dans `imputed_train/`, `{taux}` prend les valeurs `10`, `20`, `30`, `50` et `70`. Les jeux de données d'origine et les fichiers train/validation/test sont référencés ci-dessus ; les résultats numériques et les figures sont conservés sous `data/results/`.

## Installation

Créer un environnement virtuel puis installer les dépendances :

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Si l'exécution des scripts PowerShell est restreinte, activer l'environnement avec `.\.venv\Scripts\activate.bat` dans l'invite de commandes Windows. Ouvrir ensuite le dépôt dans Jupyter Notebook ou JupyterLab et exécuter les notebooks dans l'ordre indiqué.

## Technologies

Python, Jupyter, Pandas, NumPy, scikit-learn, TensorFlow/Keras, Optuna et Matplotlib.
