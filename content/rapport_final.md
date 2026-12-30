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
