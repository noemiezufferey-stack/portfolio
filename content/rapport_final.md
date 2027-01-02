# Rapport final

## Contexte et objectifs
Aujourd'hui le retrait glaciaire est un sujet majeur dans les sciences de l'environnement. En effet, les conséquences de celui-ci sont multiples, la création de lacs proglaciaires en est un exemple. Ils se forment quand les surcreusements du lit rocheux se remplissent d'eau glaciaire provenant d'un glacier qui fond en amont. Ces nouveaux lacs peuvent avoir un impact positif, dans le cas où ils créent de nouvelles retenues d'eau exploitables mais aussi d'un point de vue paysager en créant de nouveaux points d'intérêt touristiques. À l'inverse, ils peuvent aussi présenter un danger majeur dans le cas d'une rupture qui provoquerait ainsi une inondation massive. 
Cela m'a amené à la question de recherche suivante : Dans quelle mesure les caractéristiques topographiques du lit rocheux sous-glaciaire (profondeur moyenne, pente, altitude) et la superficie du glacier d'origine permettent-elles de prédire la superficie future des lacs proglaciaires dans le bassin de la Grande Dixence ?
Les objectifs principaux étaient tout d'abord de déterminer spatialement les dépressions potentielles à l'aide des données topographiques et glaciologiques officielles. Ensuite, l'ajustement et l'évaluation d'un modèle de régression linéaire sur la superficie pour cartographier les prédictions. 
L'hypothèse principale était que la profondeur moyenne de la dépression et la pente sont les facteurs explicatifs de la superficie future des lacs (une dépression peu profonde et peu pentue favoriserait un lac plus vaste). 

## Méthodologie 

### Géodonnées 
| Donnée | Source & lien public | Format / Résolution | Incertitude de mesure |
| :--- | :--- | :--- | :--- |
| **MNT (`swissALTI3D`)** | [swisstopo](https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d) | Raster (0.5 m / 2 m) | ±0.5 m à ±1–3 m en haute montagne |
| **Lit rocheux (`SwissBEDROCK`)** | [swisstopo](https://www.swisstopo.admin.ch/fr/swissbedrock) | Raster | `[± ... m selon la zone glaciaire]` |
| **Vecteurs (`swissTLM3D`)** | [swisstopo](https://www.swisstopo.admin.ch/fr/modele-du-paysage-swisstlm3d) | Vecteur (lignes / polygones) | ±0.2 m à ±1.5 m (planimétrie) |
| **Inventaire des glaciers (SGI)** | [GLAMOS](https://www.glamos.ch/) | Vecteur (polygones) | `[± ... % sur la surface glaciaire]` |
| **Ouvrages hydroélectriques (WASTA 2025)** | [OFEN](https://www.bfe.admin.ch/) | Vecteur (points / lignes) | Précision cadastrale / schématique |

### Chaîne de pré-traitement 
Mon projet est organisé dans un Geopackage ('projet_dixence.gpkg') qui contient toutes les données vectorielles, structuré en 4 groupes : sources, temp (pour les couches temporaires issues de certaines étapes), input_lacs_analyse (jeu de données d'analyse nettoyé créé par le Modeleur graphique QGIS) et enfin results_lacs_predictions (résultats finaux exportés). 
Toutes les étapes ont été réalisés dans le Modeleur QGIS : 
1. Harmonisation des couches en EPSG:2056 et découpage selon le périmètre du complexe Grande Dixence, établi selon les infrastructures de Grande Dixence SA.
2. Calcul des statistiques zonales (profondeur, moyenne, pente altitude) sur chaque dépression.
3. Transformation log10 de la variable cible, superficie en m2 (l'ajustement logarithmique permet de corriger la forte asymétrie des superficies et de respecter l'hypothèse des moindres carrées), ajustement du modèle de régression linéaire, calcul des intervalles et export vers la couche results_lacs_predictions.
4. Le schéma complet du Modeleur est en annexe.

### Résultats
1) Distribution spatiale des futurs lacs proglaciaires 
[Projet_Dixence_Noemie_Zufferey.pdf](https://github.com/user-attachments/files/37096210/Projet_Dixence_Noemie_Zufferey.pdf)
Cette carte présente la superficie des N = 93 futurs lacs proglaciaires à l'échelle du bassin versant du complexe de la Grande Dixence. 
D'un point de vue spatial, on observe deux zones de concentration principales : 
* Le glacier d'Otemma et le Val d'Arolla
* Le fond du Val d'Anniviers
Ces regroupements s'expliquent par la présence de nombreux glaciers de taille importante dans ces secteurs de haute altitude.
On constate également que la majorité des lacs prédits se situent à proximité du périmètre défini mais pas directement à l'intérieur. 

2) Analyse exploratoire et retour sur les hypothèses 
<img width="3000" height="1800" alt="eda_dixence" src="https://github.com/user-attachments/assets/55deea5f-38be-4bbe-b38f-180737a42a52" />
L'analyse exploratoire permet de tester les hypothèses initiales: on remarque que seules la profondeur er la pente présentent une corrélation linéaire suffisante avec la superficie des cuvettes, à l'inverse l'altitude et la superficie du glacier initial ne joue pas de rôle.

3) Régression spatialisée
Un modèle de régression linéaire ordinaire (OLS) a été ajusté sur les N = 93 cuvettes sous-glaciaires pour prédire le log 10 de leur superficie ($\log_{10}(\text{Surface [m²]})$), ces prédiction son ensuite été cartopgraphiés sur la zone d'étude. Le modèle présente un R2 = 0.55 ce qui explique que les deux variables topographiques profondeur et pente sont les seules explicatives, les 45% restants s'expliquent par d'autres facteurs pas pris en compte dans le modèle.
Le RMSE = 0,41, n'est pas directement exploitable car en raison du travail avec le log10 celui représente en réalité un facteur multiplicatif de 2.57, ce qui signifie que la superficie prédite par le modèle d'un lac peut s'écarter d'un facteur 2,6 de celui calculé par soustraction du MNT et du lit rocheux, ce qui donne un ordre de grandeur relativement fiable.
Les intervalles de prédiction à 95% (IP 95%) ont été retenus plutôt que les intervalles de confiance car celui-ci ne quantifie que l'incertitude sur la tendance moyenne alors que l'IP 95% présente la marge d'erreur associée à chaque futur lac.
La largeur de l'IP 95 varie entre 1,6 et 1,8, réajusté en log 10 cela représente une variation entre 40 et 63, cela signifie que la surface réelle d'un futur lac peut varier d'un facteur 40 à 60 entre le scénario minimum et maximum, ce qui signifie une incertitude d'environ 6 à 8x plus ou moins. Cela nous amène au fait que le modèle donne un très bon ordre de grandeur relatif mais l'incertitude absolue est trop large pour prédire la surface exact des lacs, un modèle physique plus poussé avec d'autres paramètres serait nécessaire.
Enfin, nous constatons selon les résidus, que les erreurs sont globalement bien réparties autour de zéro et quelles sont légèrement plus marquées pour les plus grandes dépressions.

### Données et métadonnées 
https://unils-my.sharepoint.com/:u:/r/personal/noemie_zufferey_1_unil_ch/_layouts/15/onedrive.aspx?id=%2Fpersonal%2Fnoemie%5Fzufferey%5F1%5Funil%5Fch%2FDocuments%2FDocuments%2FGeoinformatique%5FII%2FZufferey%5FNoemie%5FProjet%5FGeoinformatique%2Ezip&parent=%2Fpersonal%2Fnoemie%5Fzufferey%5F1%5Funil%5Fch%2FDocuments%2FDocuments%2FGeoinformatique%5FII&share=cQo5O%2D%5FBT%5FFmSro5ZFOf80iMEgUDaD1y7KWTp0XnY%2DK9CJz%2DQg

### Déclaration sur l'usage de l'IA 
L'intelligence artificielle (Gemini) a été utilisée pour retrouver les informations dans le cours ainsi que pour la rédaction des codes et la résolution des erreurs. Elle a également été utilisée pour des précisions théoriques notamment pour tout ce qui concerne l'analyse des résultats avec R2, RMSE, incertitudes et résidus. Enfin, celle-ci a été utilisée pour une relecture grammaticale et orthographique des différentes sections écrites du projet. 





