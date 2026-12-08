# New Car · prix des voitures d'occasion

🇫🇷 [Français](#français) · 🇬🇧 [English](#english)

## Français

Projet d'école réalisé en équipe à La Plateforme_ (Marseille) : comprendre ce qui fait le prix d'une voiture d'occasion, puis estimer le prix d'un véhicule pour un client fictif, Martin.

**Données** : 301 voitures d'occasion, 9 colonnes (année, prix de vente, prix neuf, kilométrage, carburant, type de vendeur, boîte de vitesses, nombre de propriétaires).

### Démarche (`notebook.ipynb`)

1. **Exploration** : distributions et comparaisons par catégorie (carburant, boîte de vitesses) avec Seaborn.
2. **Âge et prix** : corrélation de Pearson de −0,24, une relation négative mais faible.
3. **Régression univariée** : prix selon l'âge, avec SciPy puis scikit-learn ; les deux donnent les mêmes résultats.
4. **Régression multiple** : prix selon le kilométrage et la boîte de vitesses.
5. **Évaluation sur un jeu de test** (R², R² ajusté, RMSE, MAE) : le modèle multiple fait un peu mieux (R² 0,11 contre 0,09), mais les deux restent faibles. Le prix neuf, très corrélé au prix de vente (0,88), serait la variable à ajouter.
6. **Estimation pour Martin** : environ 8,8 (unité du jeu de données) pour une voiture manuelle de 6 ans et 100 000 km.
7. **Régression linéaire codée à la main** avec NumPy, par descente de gradient (`bonus/linearegression.py`).
8. **Classification** : prédire la boîte de vitesses, évaluée par une matrice de confusion.

### Lancer

```bash
pip install pandas numpy scipy scikit-learn seaborn matplotlib jupyter
jupyter notebook notebook.ipynb
```

## English

School team project at La Plateforme_ (Marseille): understand what drives the price of a used car, then estimate a price for a fictional customer, Martin.

**Data**: 301 used cars, 9 columns (year, selling price, new price, mileage, fuel, seller type, transmission, number of owners).

### Approach (`notebook.ipynb`)

1. **Exploration**: distributions and comparisons by category (fuel, transmission) with Seaborn.
2. **Age and price**: Pearson correlation of −0.24, a negative but weak relationship.
3. **Simple regression**: price by age, with SciPy then scikit-learn; both give the same results.
4. **Multiple regression**: price by mileage and transmission.
5. **Test-set evaluation** (R², adjusted R², RMSE, MAE): the multiple model does slightly better (R² 0.11 vs 0.09), but both stay weak. The new price, strongly correlated with the selling price (0.88), is the variable to add.
6. **Estimate for Martin**: about 8.8 (dataset unit) for a 6-year-old manual car with 100,000 km.
7. **Hand-written linear regression** with NumPy, using gradient descent (`bonus/linearegression.py`).
8. **Classification**: predicting the transmission, evaluated with a confusion matrix.

### Run

```bash
pip install pandas numpy scipy scikit-learn seaborn matplotlib jupyter
jupyter notebook notebook.ipynb
```
