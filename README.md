# Atelier Scikit-learn – Capteurs IoT

## Contexte

Ce projet fait suite aux ateliers Pandas, Matplotlib et Seaborn menés sur le même jeu de données de capteurs IoT. Il vise à construire un modèle de Machine Learning capable de prédire automatiquement l'état d'un capteur (OK, ALERTE, ERREUR) à partir de ses mesures de température, humidité, pression et consommation.

## Structure du projet

```
atelier_scikit-learn_iot/
│
├── data/
│   └── mesures_capteurs.csv
│
├── notebooks/
│   └── atelier_scikit-learn_iot.ipynb
│
└── models/
    ├── modele_capteurs.joblib
    └── modele_capteurs.pkl
```

## Contenu du notebook

1. Gestion des doublons
2. Sélection de la cible (y) et des caractéristiques (X)
3. Découpage train/test stratifié
4. Gestion des valeurs manquantes (imputation par la médiane)
5. Mise à l'échelle (StandardScaler)
6. Entraînement et prédiction avec un modèle KNN
7. Évaluation du modèle (accuracy, matrice de confusion, rapport de classification)
8. Sauvegarde du modèle (Joblib et Pickle)
9. Chargement du modèle et prédiction sur une nouvelle mesure
10. Bonus : effet du nombre de voisins k et comparaison avec un RandomForestClassifier équilibré

## Utilisation

Ouvrir `notebooks/atelier_scikit-learn_iot.ipynb` et exécuter les cellules dans l'ordre. Les modèles entraînés sont sauvegardés dans `models/`.
