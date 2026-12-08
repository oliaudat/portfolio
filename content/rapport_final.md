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

2.3 Résultats
Présente tes résultats (au moins une carte, complétée si besoin de graphiques ou de statistiques) et analyse-les au regard de tes objectifs et hypothèses.

1) Régression spatialisée : ajuste au moins un modèle de régression ou de classification dont tu cartographies les prédictions sur ta zone d’étude. Donne ses intervalles de confiance (incertitude sur la relation estimée) ou ses intervalles de prédiction (incertitude sur chaque valeur individuelle prédite) en justifiant ton choix.

2) Incertitudes : estime quantitativement les incertitudes de mesure, d’estimation et de visualisation, avec les valeurs et unités pertinentes. Si tes résultats s’écartent de tes attentes, discute en 1–2 phrases des limites des données ou des difficultés techniques rencontrées.

2.4 Données et métadonnées (lien géopackage)
