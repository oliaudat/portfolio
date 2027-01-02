## 1. Contexte et objectifs

- Question de recherche : Quelle est la vulnérabilité des communes de Martigny et Martigny-Combe vis-à-vis de ses dangers naturels ?
  
- Hypothèses : il y aura des zones de dangers accumulés entre (dangers d'eaux, de chute, de glissement et d'avalanches) qui permettront de créer une carte de dangers des communes de Martigny et Martigny-Combe combinés. On pourra en parallèle prédire ces dangers avec des variables explicatives que l'on va calculer avec des facteurs pouvant accentuer ces dangers (comme la pente des terrains, la présence de falaise, et la proximité avec les flux d'eau non contrôlés).

# Tableau de données : 

- Variables à expliquer : Secteur de danger glissement ; Secteur de danger eau ; Secteur de danger chute ; Secteur de danger avalanches. Les 4 se trouvent à la même adresse : https://geodienste.ch/db/gefahrenkarten/fra, 01.11.2016, EPSG:4326 - WGS 84, vectoriel (Polygones), fournisseur Canton du Valais

- Variables d'entrée : Communes
Provenant du Géopackage tp3.gpkg, Polygones (MultiPolygon), EPSG:21781 - CH1903 / LV03, 01.11.2026, fournisseur M.Beucler Cours Géoinformatique II
https://gse-unil.github.io/2026_Geoinformatique_II/tps/qgis/tp03-qgis/

- Variables explicatives :
1) Couche swissALTI3D : MNT d'altitude en format raster me permet d'extraire un raster de la pente, de l'exposition et également mettre en évidence les falaises avec des pentes de plus de 45 degrés. Il faut sélectionner par communes ces données et télécharger en deux fois (Martigny et Martigny-Combe) tout les rasters en fichier csv. 
https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d#swissALTI3D---Download, 24.11.2026, fournisseur public swisstopo, raster GEOTIFF, 1 bande, résolution 2m x 2m (taille du pixel)
2) Couches eaux courantes et stagnantes : stehendes gewasser et fliessgewaesser deux couches vectorielles à ajouter depuis le géopackage suivant : swisstlm3d_2026-02_2056_5728.gpkg 
https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d#swissTLM3D---Download, 08.12.2026, fournisseur public swisstopo, vectoriel (Line (LineStringZ))

organisation du GeoPackage
instructions pour reproduire le notebook

## 2. Méthodologie

# Géodonnées : zone d'étude

Etape I : réduire les couches à la zone d'étude ! Attention cette couche est en EPSG:21781, il faut donc tout d'abord reprojeter la couche en l'exportant en changeant le SCR en celui du projet EPSG:2056.
Ajouter les couches 'Communes' sur QGIS. Utiliser l'outil 'Sélectionner par expression' puis écrire dans la zone de texte : "NAME" IN ('Martigny', 'Martigny-Combe'). Exporter ces deux communes dans un geopackage et nommer la couche : communes_clipped. Nous pouvons ensuite également utiliser l'outil dissolve (regrouper) pour fusionner la couche communes_clippes et n'avoir qu'une seule donnée dans la table d'attribut : c'est la couche communes_dissolved.


Afin de récolter des données de prédiction j'ai ajouté des nouvelles couches pour les variables explicatives :
-Une grille de 1000m x 1000m dans la zone des deux communes. Pour ce faire il suffit d'utiliser l'outil créer une grille trouvable dans vecteurs > outils de recherche. Il faut sélectionner les paramètres suivants : rectangle (polygone), étendue de la grille : calculer depuis la couche communes_dissolved, espacement horizontal et vertical de 1000m et un SCR = EPSG:2056 - CH1903+ /LV95. Cependant la grille ne suit pas exactement les limites des communes : il faut donc couper ce qui dépasse avec l'outil clip trouvable dans Vecteur > Outil de géotraitement > Couper. Prendre la grille en couche d'entrée puis communes_dissolved comme couche de superposition. On obtient la couche grille_clipped que nous utiliserons à l'avenir. 

-Couches swissALTI3D : MNT d'altitude en format raster, il y a au début qu'un tableau dans un fichier CSV. Pour la commune de Martigny le csv contient 55 liens de rasters GeoTIFF. Idem pour la commune de Martigny-Combe. Nous voulons tous les fusionner en un raster final. Pour ceci il faut uniquement 3 étapes, copier la colonne A1 à A55 de excel à un bloc-note (format txt), ouvrir le terminal PowerShell dans une zone vide dans mon dossier de géoinformatique (où se trouve le fichier txt) et écrire (avec le nom du fichier txt corrigé) : Get-Content .\raster_my.txt | ForEach-Object { Invoke-WebRequest $_ -OutFile (Split-Path $_ -Leaf) }. Cela va créer les 55 rasters individuellement que l'on peut ajouter sur QGIS pour fusionner. Il faut donc ensuite créer un raster virtuel dans raster > divers > créer un raster virtuel et sélectionner les 55 rasters de la commune afin de tous les fusionner dans un seul raster par commune. (Faire la même pour l'autre commune, puis fusionner les deux). 

-Prendre les couches d'eaux stagantes et courantes, les couper selon les communes : sélection par localisation avec la couche communes_clipped, et cliquer sur intersect.
Dans la table des attributs de la couche fliessgewaesser, dans la colonne objektart, on constate qu'il y a plusieurs types d'eau courante, on garde Fliessgewaesser et Bisse Suone. J'ai enlevé les canaux de drainage et les canaux sous pression ainsi que les cours d'eau artificiels tels que les seeachse. 
Cependant comme j'ai remarqué que cette couche ne prenait pas en compte le lac du Rosel, j'ai rajouté la couche stehendes_gewasser pour obtenir des données plus précises.

Pour créer une base de données à prédire, j'ai utilisé l'outil statistique de zone entre la grille de 1km et les différents rasters expliqués ci-dessus. Pour tout garder dans une seule table d'attribut j'ai joint les attributs par valeurs de champs.
Par exemple pour le raster de l'exposition, j'ai également sélectionné les versants orientés nord-sud par la sélection suivante : cos("exposition@1" * 3.14159265 / 180) afin de trouver une moyenne autour de -0,2 à 0,7 environ. (Sachant que les versants Sud sont négatifs, proche de zéro plats et proche de 1 du côté nord de manière générale). Ces données sont dans la couche Variables_explicatives.

Afin de préparer les données à prédire, j'ai préparé les couches vectorielles des dangers eau-chute-glissement-avalanche en les découpant selon la zone des communes, puis j'ai fusionné (Dissolve) chaque couche pour avoir plus qu'un polygone de chaque danger. Ensuite j'ai utilisé l'outil "Analyse de superposition" afin de compter le nombre de danger qu'il y a dans chaque carré de la grille (l'outil calcule la surface et le pourcentage de recouvrement). Ceci pour chaque couche en ajoutant bien le préfixe de chaque danger dedans pour que lors de la fusion des 4 dangers dans la même couche on puisse comparer les colonnes ensemble pour dire si oui il y a un danger (faible, moyen, élevé) avec un 1 ou non : dangers résiduels et non-exposés enlevés de la table d'attribut et faisant donc 0. 
Etablissons un degré de danger à 1 si le carré de la grille est recouvert à plus de 10% d'un degré de danger positif. Cette étape se passe par la calculatrice de champs grâce à cette formule : CASE WHEN "eau_pourcentage" > 10 THEN 1 ELSE 0 END. Sachant que le degré de glissement est inférieur à 5% il ne donnera jamais de donnée de danger malheureusement. Après création de la colonne nb_dangers qui additionne les 4 degrés de dangers, on observe qu'aucune zone ne contient plus de 2 dangers cumulés (et même seulement 7 entités). Il y a aussi de nombreuses zones non-exposées. Ce qui est bien heureux compte-tenu que la zone de recherche contient une assez grande ville, cependant pour améliorer l'étude nous allons donc améliorer la sensiblité du danger. Essayons donc à 5%. Avec une répartition de 5% nous avons une zone à 3 dangers cumulés et 11 avec 2 dangers cumulés. Ces données se trouvent dans la couche Jointure_dangers_5pc. 

# Chaîne de pré-traitements

## 3. Résultats

Le code python a donné une régression linéaire multiple que voici:

<img width="809" height="243" alt="image" src="https://github.com/user-attachments/assets/625a03d0-5480-4308-a11e-7b5d577b826f" />


1) Régression spatialisée : ajuste au moins un modèle de régression ou de classification dont tu cartographies les prédictions sur ta zone d’étude. Donne ses intervalles de confiance (incertitude sur la relation estimée) ou ses intervalles de prédiction (incertitude sur chaque valeur individuelle prédite) en justifiant ton choix.

2) Incertitudes : estime quantitativement les incertitudes de mesure, d’estimation et de visualisation, avec les valeurs et unités pertinentes. Si tes résultats s’écartent de tes attentes, discute en 1–2 phrases des limites des données ou des difficultés techniques rencontrées.


## 4. Données et métadonnées (lien de téléchargement)
