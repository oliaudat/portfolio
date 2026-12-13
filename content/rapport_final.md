# Rapport final

2.1 Contexte et objectifs

2.2 Méthodologie
Géodonnées : décris brièvement tes données d’origine ; quantifie leur incertitude de mesure (avec les unités) ; donne leur source et leur lien public de téléchargement.

Chaîne de pré-traitement : décris-la assez clairement pour qu’elle puisse être reproduite, et ajoute son schéma en annexe.

Afin de récolter des données de prédiction j'ai ajouté des nouvelles couches pour les variables explicatives :
Une grille de 1000m x 1000m dans la zone des deux communes.
Couche swissALTI3D : MNT d'altitude en format raster me permet d'extraire un raster de la pente, de l'exposition et également mettre en évidence les falaises avec des pentes de plus de 45 degrés.
Couche eau : Fliessgewaesser et Bisse Suone gardés. J'ai enlevé les canaux de drainage et les canaux sous pression ainsi que les cours artificiels tels que les seeachse. Pour remplacer les petits lacs ou étangs j'ai sorti la couche stehendes gewasser pour sélectionner par localisation dans les communes.

Pour créer des bases de données à prédire j'ai utilisé l'outil statistique de zone entre la grille de 1km et les différents rasters expliqués ci-dessus. Pour tout garder dans une seule table d'attribut j'ai joint les attributs par valeurs de champs.
Par exemple pour le raster de l'exposition, j'ai également sélectionné les versants orientés nord-sud par la sélection suivante : cos("exposition@1" * 3.14159265 / 180) afin de trouver une moyenne autour de -0,2 à 0,7 environ. (Sachant que les versants Sud sont négatifs, proche de zéro plats et proche de 1 du côté nord de manière générale).

Afin de préparer les données à prédire, j'ai préparé les couches vectorielles des dangers eau-chute-glissement-avalanche en les découpant selon la zone des communes, puis j'ai fusionné (Dissolve) chaque couche pour avoir plus qu'un polygone de chaque danger. Ensuite j'ai utilisé l'outil "Analyse de superposition" afin de compter le nombre de danger qu'il y a dans chaque carré de la grille (l'outil calcule la surface et le pourcentage de recouvrement). Ceci pour chaque couche en ajoutant bien le préfixe de chaque danger dedans pour que lors de la fusion des 4 dangers dans la même couche on puisse comparer les colonnes ensemble pour dire si oui il y a un danger (faible, moyen, élevé) avec un 1 ou non : dangers résiduels et non-exposés enlevés de la table d'attribut et faisant donc 0. Etablissons un degré de danger à 1 si le carré de la grille est recouvert à plus de 10% d'un degré de danger positif. Cette étape se passe par la calculatrice de champs grâce à cette formule : CASE WHEN "eau_pourcentage" > 10 THEN 1 ELSE 0 END. Sachant que le degré de glissement est inférieur à 5% il ne donnera jamais de donnée de danger malheureusement. Après création de la colonne nb_dangers qui additionne les 4 degrés de dangers, on observe qu'aucune zone ne contient plus de 2 dangers cumulés (et même seulement 7 entités). Il y a aussi de nombreuses zones non-exposées. Ce qui est bien heureux compte-tenu que la zone de recherche contient une assez grande ville, cependant pour améliorer l'étude nous allons donc améliorer la sensiblité du danger. Essayons donc à 5%. Avec une répartition de 5% nous avons une zone à 3 dangers cumulés et 11 avec 2 dangers cumulés. 

Code Python pour la régression linéaire :

2.3 Résultats
Présente tes résultats (au moins une carte, complétée si besoin de graphiques ou de statistiques) et analyse-les au regard de tes objectifs et hypothèses.

1) Régression spatialisée : ajuste au moins un modèle de régression ou de classification dont tu cartographies les prédictions sur ta zone d’étude. Donne ses intervalles de confiance (incertitude sur la relation estimée) ou ses intervalles de prédiction (incertitude sur chaque valeur individuelle prédite) en justifiant ton choix.

2) Incertitudes : estime quantitativement les incertitudes de mesure, d’estimation et de visualisation, avec les valeurs et unités pertinentes. Si tes résultats s’écartent de tes attentes, discute en 1–2 phrases des limites des données ou des difficultés techniques rencontrées.

2.4 Données et métadonnées (lien géopackage)
