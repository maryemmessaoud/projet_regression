# Projet de régression et d'évaluation des méthodes d'imputation

## 1. Présentation du projet

Ce projet étudie l'impact des données manquantes sur les performances d'un modèle de régression utilisant un réseau de neurones développé avec TensorFlow et Keras.

L'objectif est de comparer différentes méthodes de traitement des valeurs manquantes et d'évaluer leur influence sur la qualité des prédictions.

## 2. Jeu de données

Le projet utilise le jeu de données California Housing.

- Nombre d'observations : 20 640
- Nombre de variables : 9
- Variable cible : `MedHouseVal`
- Variables explicatives : 8
- Découpage : 80 % entraînement et 20 % test

Le jeu de test reste complet et inchangé pour comparer les différents scénarios.

## 3. Génération des données manquantes

Trois mécanismes sont étudiés :
- MCAR : Missing Completely At Random
- MAR : Missing At Random
- MNAR : Missing Not At Random

Les taux étudiés sont : 10 %, 20 %, 30 %, 50 % et 70 %.

## 4. Méthodes d'imputation

- Suppression des observations incomplètes (Deletion)
- Imputation par la moyenne (Mean)
- Imputation par la médiane (Median)
- Imputation par le mode (Most Frequent)
- Imputation par KNN
- Imputation itérative (Iterative Imputer / MICE)

## 5. Modèle de prédiction

Le modèle principal est un réseau de neurones pour la régression, implémenté avec TensorFlow et Keras.

Les performances sont évaluées avec les métriques MAE, MSE, RMSE et R².
Un modèle baseline est également entraîné sur les données complètes.

## 6. Principaux résultats

L'évaluation comprend 90 scénarios expérimentaux :
- 89 scénarios évaluables
- 1 scénario non évaluable : MCAR à 70 % avec suppression des observations

Résultats du modèle baseline :

| Métrique | Valeur |
|---|---:|
| MAE | 0.3620 |
| MSE | 0.2879 |
| RMSE | 0.5366 |
| R² | 0.7803 |

Les résultats montrent que l'impact des données manquantes dépend du mécanisme, du taux de valeurs manquantes et de la méthode d'imputation.

## 7. Organisation du projet

- `data/` : données originales, données avec valeurs manquantes, données imputées et résultats d'évaluation.
- `notebooks/` : notebooks de préparation, génération, imputation, modélisation et analyse.
- `documentation/` : documentation du projet.
- `results/` : résultats et graphiques.
- `requirements.txt` : dépendances Python.

## 8. Installation et utilisation

Cloner le dépôt GitHub, puis créer un environnement virtuel :

```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

Ouvrir ensuite les notebooks dans Jupyter et les exécuter dans l'ordre numérique.

## 9. Technologies utilisées

Python, Pandas, NumPy, Scikit-learn, TensorFlow, Keras, Matplotlib, Seaborn et Jupyter Notebook.

## 10. Conclusion

Ce projet permet d'étudier l'influence des données manquantes sur un modèle de régression et de comparer plusieurs stratégies d'imputation dans différents contextes expérimentaux.
