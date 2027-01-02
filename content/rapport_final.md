## 0. Contexte et objectifs
question de recherche, hypothèses, variables, tableau des données (source et lien de téléchargement, licence, date de téléchargement, résolution), organisation du GeoPackage, instructions pour reproduire le notebook

## 1. Configuration	imports, chemins relatifs, graine aléatoire


## 2. Données sources	chargement des couches source
Géodonnées : décris brièvement tes données d’origine ; quantifie leur incertitude de mesure (avec les unités) ; donne leur source et leur lien public de téléchargement. 

## 3. Analyse exploratoire
Afin de récolter des données de prédiction j'ai ajouté des nouvelles couches pour les variables explicatives :
Une grille de 1000m x 1000m dans la zone des deux communes.
Couche swissALTI3D : MNT d'altitude en format raster me permet d'extraire un raster de la pente, de l'exposition et également mettre en évidence les falaises avec des pentes de plus de 45 degrés.
Couche eau : Fliessgewaesser et Bisse Suone gardés. J'ai enlevé les canaux de drainage et les canaux sous pression ainsi que les cours artificiels tels que les seeachse. Pour remplacer les petits lacs ou étangs j'ai sorti la couche stehendes gewasser pour sélectionner par localisation dans les communes.

Pour créer des bases de données à prédire j'ai utilisé l'outil statistique de zone entre la grille de 1km et les différents rasters expliqués ci-dessus. Pour tout garder dans une seule table d'attribut j'ai joint les attributs par valeurs de champs.
Par exemple pour le raster de l'exposition, j'ai également sélectionné les versants orientés nord-sud par la sélection suivante : cos("exposition@1" * 3.14159265 / 180) afin de trouver une moyenne autour de -0,2 à 0,7 environ. (Sachant que les versants Sud sont négatifs, proche de zéro plats et proche de 1 du côté nord de manière générale). Ces données sont dans la couche Variables_explicatives.

Afin de préparer les données à prédire, j'ai préparé les couches vectorielles des dangers eau-chute-glissement-avalanche en les découpant selon la zone des communes, puis j'ai fusionné (Dissolve) chaque couche pour avoir plus qu'un polygone de chaque danger. Ensuite j'ai utilisé l'outil "Analyse de superposition" afin de compter le nombre de danger qu'il y a dans chaque carré de la grille (l'outil calcule la surface et le pourcentage de recouvrement). Ceci pour chaque couche en ajoutant bien le préfixe de chaque danger dedans pour que lors de la fusion des 4 dangers dans la même couche on puisse comparer les colonnes ensemble pour dire si oui il y a un danger (faible, moyen, élevé) avec un 1 ou non : dangers résiduels et non-exposés enlevés de la table d'attribut et faisant donc 0. Etablissons un degré de danger à 1 si le carré de la grille est recouvert à plus de 10% d'un degré de danger positif. Cette étape se passe par la calculatrice de champs grâce à cette formule : CASE WHEN "eau_pourcentage" > 10 THEN 1 ELSE 0 END. Sachant que le degré de glissement est inférieur à 5% il ne donnera jamais de donnée de danger malheureusement. Après création de la colonne nb_dangers qui additionne les 4 degrés de dangers, on observe qu'aucune zone ne contient plus de 2 dangers cumulés (et même seulement 7 entités). Il y a aussi de nombreuses zones non-exposées. Ce qui est bien heureux compte-tenu que la zone de recherche contient une assez grande ville, cependant pour améliorer l'étude nous allons donc améliorer la sensiblité du danger. Essayons donc à 5%. Avec une répartition de 5% nous avons une zone à 3 dangers cumulés et 11 avec 2 dangers cumulés. Ces données se trouvent dans la couche Jointure_dangers_5pc. 

Code Python pour la régression linéaire :

import geopandas as gpd
import matplotlib.pyplot as plt
import pandas as pd
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_absolute_error, r2_score
from sklearn.model_selection import GroupKFold, cross_val_predict
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler

FICHIER = r"C:\Users\Océane\OneDrive - Université de Lausanne\BA3\Géoinformatique II\Projet.gpkg"
COUCHE = "jointure_dangers_5pc"
CIBLE = "nb_dangers5"
VARIABLES = ["alti_mean", "pente_mean", "expo_mean",
             "falaise_mean", "fluxdeau_mean"]

dangers = gpd.read_file(FICHIER, layer=COUCHE)
variables = gpd.read_file(FICHIER, layer="variables_explicatives")

# Jointure des deux couches sur l'identifiant de la cellule
grille = dangers.merge(variables[["id"] + VARIABLES], on="id",
                       how="left", validate="one_to_one")

print(grille[VARIABLES + [CIBLE]].describe())

manquantes = [c for c in VARIABLES + [CIBLE] if c not in grille.columns]
if manquantes:
    raise SystemExit(f"Colonnes à renommer dans le script : {manquantes}")

grille[VARIABLES + [CIBLE]] = grille[VARIABLES + [CIBLE]].apply(
    pd.to_numeric, errors="coerce")
donnees = grille.dropna(subset=VARIABLES + [CIBLE]).copy()
print(f"{len(donnees)} cellules utilisées sur {len(grille)}")

X, y = donnees[VARIABLES], donnees[CIBLE]

# Validation croisée par blocs de 3 km : des cellules voisines se ressemblent,
# un tirage aléatoire donnerait un score trop optimiste
centres = donnees.geometry.centroid
blocs = ((centres.x // 3000).astype(int).astype(str) + "_"
         + (centres.y // 3000).astype(int).astype(str))

modele = make_pipeline(StandardScaler(), LinearRegression())
cv = GroupKFold(n_splits=min(5, blocs.nunique()))
donnees["prediction"] = cross_val_predict(modele, X, y, groups=blocs, cv=cv)
donnees["residu"] = y - donnees["prediction"]

print(f"R² (validation spatiale) : {r2_score(y, donnees['prediction']):.3f}")
print(f"Erreur absolue moyenne : {mean_absolute_error(y, donnees['prediction']):.3f}")

modele.fit(X, y)
print("\nCoefficients standardisés :")
print(pd.Series(modele[-1].coef_, index=VARIABLES).sort_values())

# --- Cartes ---
fig, axes = plt.subplots(1, 3, figsize=(18, 6))
cartes = [(CIBLE, "Observé", "YlOrRd"),
          ("prediction", "Prédit", "YlOrRd"),
          ("residu", "Résidus (observé - prédit)", "RdBu_r")]
for ax, (colonne, titre, couleurs) in zip(axes, cartes):
    options = {}
    if colonne == "residu":
        limite = donnees["residu"].abs().max()
        options = {"vmin": -limite, "vmax": limite}
    else:
        options = {"vmin": 0, "vmax": max(y.max(), donnees["prediction"].max())}
    donnees.plot(column=colonne, cmap=couleurs, legend=True, ax=ax,
                 edgecolor="grey", linewidth=0.3, **options)
    ax.set_title(titre)
    ax.set_axis_off()

plt.tight_layout()
plt.savefig("cartes_regression.png", dpi=200)
plt.show()

donnees.to_file("resultats_regression.gpkg", driver="GPKG")

## 4. Chaîne de pré-traitements
## 5. Modélisation

Le code python a donné une régression linéaire multiple que voici:

<img width="809" height="243" alt="image" src="https://github.com/user-attachments/assets/625a03d0-5480-4308-a11e-7b5d577b826f" />


1) Régression spatialisée : ajuste au moins un modèle de régression ou de classification dont tu cartographies les prédictions sur ta zone d’étude. Donne ses intervalles de confiance (incertitude sur la relation estimée) ou ses intervalles de prédiction (incertitude sur chaque valeur individuelle prédite) en justifiant ton choix.

2) Incertitudes : estime quantitativement les incertitudes de mesure, d’estimation et de visualisation, avec les valeurs et unités pertinentes. Si tes résultats s’écartent de tes attentes, discute en 1–2 phrases des limites des données ou des difficultés techniques rencontrées.


## 6. Résidus	analyse et carte des résidus
## 7. Prédictions et incertitudes	carte des prédictions, intervalles de confiance ou de prédiction
## 8. Export	couches input et results dans le GeoPackage
## 9. Conclusion	réponse à la question de recherche, limites
