## 1. Contexte et objectifs

- Question de recherche : Quelle est la vulnérabilité des communes de Martigny et Martigny-Combe vis-à-vis de ses dangers naturels ?
  
- Hypothèses : Il y aura des zones de dangers accumulés entre (dangers d'eaux, de chute, de glissement et d'avalanches) qui permettront de créer une carte de dangers des communes de Martigny et Martigny-Combe combinés. On pourra en parallèle prédire ces dangers avec des variables explicatives que l'on va calculer avec des facteurs pouvant accentuer ces dangers (comme la pente des terrains, la présence de falaise, et la proximité avec les flux d'eau non contrôlés).

# Tableau de données : 

- Variables d'entrée : Communes
Provenant du Géopackage tp3.gpkg, Polygones (MultiPolygon), https://gse-unil.github.io/2026_Geoinformatique_II/tps/qgis/tp03-qgis/, 01.11.2026, EPSG:21781 - CH1903 / LV03, fournisseur M.Beucler Cours de Géoinformatique II.

- Variables à expliquer : Secteur de danger glissement ; Secteur de danger eau ; Secteur de danger chute ; Secteur de danger avalanches. Les 4 se trouvent à la même adresse : https://geodienste.ch/db/gefahrenkarten/fra, 01.11.2016, EPSG:4326 - WGS 84, vectoriel (Polygones), fournisseur Canton du Valais

- Variables explicatives :
1) Couche swissALTI3D : MNT d'altitude en format raster me permet d'extraire un raster de la pente, de l'exposition et également mettre en évidence les falaises avec des pentes de plus de 45 degrés. Il faut sélectionner par communes ces données et télécharger en deux fois (Martigny et Martigny-Combe) tout les rasters en fichier csv. 
https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d#swissALTI3D---Download, 24.11.2026, fournisseur public swisstopo, raster GEOTIFF, 1 bande, résolution 2m x 2m (taille du pixel)
2) Couches eaux courantes et stagnantes : stehendes gewasser et fliessgewaesser deux couches vectorielles à ajouter depuis le géopackage suivant : swisstlm3d_2026-02_2056_5728.gpkg 
https://www.swisstopo.admin.ch/fr/modele-du-territoire-swisstlm3d#swissTLM3D---Download, 08.12.2026, fournisseur public swisstopo, vectoriel (Line (LineStringZ))

Organisation du GeoPackage


## 2. Méthodologie

### Géodonnées partie 1 : zone d'étude 
Ajouter un fond OpenstreetMap dans l'explorateur > Tuiles XYZ.

Préparation de la variable d'entrée : réduire les couches à la zone d'étude ! Attention cette couche est en EPSG:21781, il faut donc tout d'abord reprojeter la couche en l'exportant en changeant le SCR en celui du projet EPSG:2056.
Ajouter les couches 'Communes' sur QGIS. Utiliser l'outil 'Sélectionner par expression' puis écrire dans la zone de texte : "NAME" IN ('Martigny', 'Martigny-Combe'). Exporter ces deux communes dans un geopackage et nommer la couche : communes_clipped. Nous pouvons ensuite également utiliser l'outil dissolve (regrouper) pour fusionner la couche communes_clipped et n'avoir qu'une seule donnée dans la table d'attribut : c'est la couche communes_dissolved.

### Géodonnées partie 2 : variables à expliquer

Préparation des couches de Secteurs de dangers : ajouter sur le projet QGIS les quatres couches de secteur de dangers glissement, chute, eau et avalanche. Sur chaque couche il faut utiliser l'outil 'Sélection par localisation' et comparer les données en entrée de Secteur de danger par intersection avec la couche communes_dissolved. Nous avons donc les couches Eau_communes_clipped, Avalanche_communes_clipped, Chute_communes_clipped, Glissement_communes_clipped. 

Afin de trier les dangers par zones nous allons utiliser une grille pour catégoriser les zones de dangers :
Une grille de 1000m x 1000m dans la zone des deux communes. Pour ce faire il suffit d'utiliser l'outil créer une grille trouvable dans vecteurs > outils de recherche. Il faut sélectionner les paramètres suivants : rectangle (polygone), étendue de la grille : calculer depuis la couche communes_dissolved, espacement horizontal et vertical de 1000m et un SCR = EPSG:2056 - CH1903+ /LV95. Cependant la grille ne suit pas exactement les limites des communes : il faut donc couper ce qui dépasse avec l'outil clip trouvable dans Vecteur > Outil de géotraitement > Couper. Prendre la grille en couche d'entrée puis communes_dissolved comme couche de superposition. On obtient la couche grille_clipped que nous utiliserons à l'avenir. 

### Géodonnées partie 3 : variables explicatives

Afin de récolter des données de prédiction j'ai ajouté des nouvelles couches pour les variables explicatives :
-Préparation des Couches swissALTI3D : MNT d'altitude en format RASTER
Il y a au début qu'un tableau dans un fichier CSV. Pour la commune de Martigny le csv contient 55 liens de rasters GeoTIFF. Idem pour la commune de Martigny-Combe. Nous voulons tous les fusionner en un raster final. Pour ceci il faut uniquement 3 étapes, copier la colonne A1 à A55 de excel à un bloc-note (format txt), ouvrir le terminal PowerShell dans une zone vide dans mon dossier de géoinformatique (là où se trouve le fichier txt) et écrire (avec le nom du fichier txt corrigé) : Get-Content .\raster_my.txt | ForEach-Object { Invoke-WebRequest $_ -OutFile (Split-Path $_ -Leaf) }. Cela va créer les 55 rasters individuellement que l'on peut ajouter sur QGIS pour fusionner. Il faut donc ensuite créer un raster virtuel dans raster > divers > créer un raster virtuel et sélectionner les 55 rasters de la commune afin de tous les fusionner dans un seul raster par commune. (Faire la même pour l'autre commune, puis fusionner les deux avec le même outil raster virtuel).
Mais le raster est coupé par carré et dépasse la limite des communes par endroits il faut faire une découpe avec un masque étant les communes_dissolved : c'est l'outil 'Découper un raster selon une couche de masque' avec la couche source les Raster_communes (fusionnés) et en couche de masquage c'est la couche communes_clipped. Nous avons donc un raster_clipped.

A partir de ce raster découpé raster_clipped nous pouvons en tirer plusieurs informations : 
- la Pente : grâce à l'outil pente (dans Raster > Analyse > Pente)
- la présence de falaise : en partant du raster de pente nous pouvons quantifier s'il y a une falaise en ouvrant la calculatrice de champs et en entrant "pente@1" > 45 Nous pouvons créer alors un nouveau raster Falaise.
- La proximité aux falaisses

-Prendre les couches d'eaux stagantes et courantes, les couper selon les communes : sélection par localisation avec la couche communes_clipped, et cliquer sur intersect.
Dans la table des attributs de la couche fliessgewaesser, dans la colonne objektart, on constate qu'il y a plusieurs types d'eau courante, on garde Fliessgewaesser et Bisse Suone. J'ai enlevé les canaux de drainage et les canaux sous pression ainsi que les cours d'eau artificiels tels que les seeachse. 
Cependant comme j'ai remarqué que cette couche ne prenait pas en compte le lac du Rosel, j'ai rajouté la couche stehendes_gewasser pour obtenir des données plus précises.

### Géodonnées partie 4 : calculs de prédiction

Pour créer une base de données à prédire, j'ai utilisé l'outil statistique de zone entre la grille de 1km et les différents rasters expliqués ci-dessus. Pour tout garder dans une seule table d'attribut j'ai joint les attributs par valeurs de champs.
Par exemple pour le raster de l'exposition, j'ai également sélectionné les versants orientés nord-sud par la sélection suivante : cos("exposition@1" * 3.14159265 / 180) afin de trouver une moyenne autour de -0,2 à 0,7 environ. (Sachant que les versants Sud sont négatifs, proche de zéro plats et proche de 1 du côté nord de manière générale). Ces données sont dans la couche Variables_explicatives.

Ensuite j'ai utilisé l'outil "Analyse de superposition" pour lier la grille_clipped et une zone de danger p.ex Eau_communes_clipped afin de compter le nombre de danger qu'il y a dans chaque carré de la grille (l'outil calcule la surface et le pourcentage de recouvrement). Ceci pour chaque couche en ajoutant bien si possible le préfixe de chaque danger pour les colonnes par exemple d'eau_area et eau_pc. Cela aidera à la lecture pour que lors de la fusion des 4 dangers dans la même couche on puisse comparer les colonnes ensemble pour dire si oui il y a un danger (faible, moyen, élevé) avec un 1 ou non : dangers résiduels et non-exposés enlevés de la table d'attribut et faisant donc 0. Cela donne 4 couches : Eau_grille, Chute_grille, Glissement_grille et Aval_grille. Afin de les rassembler toutes ensemble il faut faire une suite de jointure par attribut (car ne peut lier que deux couches à la fois) : choisissons l'une d'entre elle en entrée Eau_grille et lions-la avec une autre par exemple Aval_grille, mais gardons toujours la liaison via la colonne fid (ou id) et sélectionnons uniquement les colonnes qui nous intéressent de garder, ici aval_pc et aval_area. Cela évitera de surcharger la table d'attribut. Il faudra ensuite joindre le résultat de cette première jointure à une 3e grille de danger par exemple Chute_grille, puis exécuter exactement le même processus pour le dernier danger ici Glissement_grille. La couche résultante c'est la jointure_dangers_fusion.

Etablissons un degré de danger à 1 si le carré de la grille est recouvert à plus de 10% d'un degré de danger positif. Cette étape se passe par la calculatrice de champs grâce à cette formule : CASE WHEN "eau_pourcentage" > 10 THEN 1 ELSE 0 END. Sachant que le degré de glissement est inférieur à 5% il ne donnera jamais de donnée de danger malheureusement. 
Après création de la colonne nb_dangers qui additionne les 4 degrés de dangers, on observe qu'aucune zone ne contient plus de 2 dangers cumulés (et même seulement 7 entités). Il y a aussi de nombreuses zones non-exposées. Ce qui est bien heureux compte-tenu que la zone de recherche contient une assez grande ville, cependant pour améliorer l'étude nous allons donc améliorer la sensiblité du danger. Essayons donc à 5%. Avec une répartition de 5% nous avons une zone à 3 dangers cumulés et 11 avec 2 dangers cumulés. Ces données se trouvent dans la couche Jointure_dangers_5pc. 

### Chaîne de pré-traitements

## 3. Résultats

1) Le code python disponible en annexe a donné une régression linéaire multiple que voici:

<img width="809" height="243" alt="image" src="https://github.com/user-attachments/assets/625a03d0-5480-4308-a11e-7b5d577b826f" />

2) Les intervalles de confiance (incertitude sur la relation estimée) ou ses intervalles de prédiction (incertitude sur chaque valeur individuelle prédite) en justifiant ton choix sont données par le code python 

3) Incertitudes : estime quantitativement les incertitudes de mesure, d’estimation et de visualisation, avec les valeurs et unités pertinentes. Si tes résultats s’écartent de tes attentes, discute en 1–2 phrases des limites des données ou des difficultés techniques rencontrées.


## 4. Données et métadonnées
Lien de téléchargement :
