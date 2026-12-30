# Modélisation de la superficie des futurs lacs proglaciaires dans le bassin de la Grande Dixence

**Cours :** Géoinformatique II — Université de Lausanne (UNIL)  
**Auteure :** Noémie Zufferey  
**Date :** Décembre 2026  
**Système de coordonnées de référence (SCR) :** EPSG:2056 (CH1903+ / LV95)

---

## 1. Objectif et question de recherche

**Contexte :**
Actuellement, le retrait glaciaire est au coeur de toutes les préocuppations, chaque année avec le réchauffement climatique, less glaciers reculent d'avantage et certains ont déjà disparu. Ces reculs ou disparitions engendrent des modifications du paysage et apportent de nouvelles problématiques. Parmi celles-ci on retrouve la formation de lac proglaciaire, au recul des glaciers les surcreusements du lit rocheux se remplissent d'eau et crée ainsi de nouveaux lacs. L'objectif de ce projet est d'étudier dans quelle mesure les caractéristiques topographiques, tels que la profondeur du surcreusement, la pente et l'altitude et la superficie d'origine du glacier affectent la superficie des futurs lacs proglaciaires. 

**Note sur la démarche :** L'objectif initial du projet visait à identifier les futurs lacs proglaciaires présentant un potentiel hydroélectrique ou une menace pour les aménagements de la Grande Dixence. Mais afin de répondre aux exigences d'une modélisation par régression linéaire, la problématique a été reformulée. 

**Question de recherche :**  
*Dans quelle mesure les caractéristiques topographiques du lit rocheux sous-glaciaire (profondeur moyenne, pente, altitude) et la superficie du glacier d'origine permettent-elles de prédire la superficie future des lacs proglaciaires dans le bassin de la Grande Dixence ?*

### 2. Hypothèses :
1. Une pente relativement faible engendrera une superficie des lacs plus importante. 
2. L'altitude aura probablement un faible impact sur la superficie. 
3. Les grands glaciers d'origine auront probablement provoqué un surcreusement important créant ainsi des cuvettes plus importantes pour la formation des lacs

### 3. Variables du modèle :
Variable à expliquer : 
- Surface en m2 des futurs lacs proglaciaires 
Variables explicatives : 
- Surface du glacier d'origine 
- L'épaisseur de glace (profondeur moyenne)
- Pente du lit rocheux 
- Altitude moyenne de la dépression 

### 4. Tableau des données sources

| Jeu de données | Couches associées dans le projet | Source & Lien de téléchargement | Licence | Date de téléchargement | Résolution / Échelle |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **SwissBEDROCK** *(Toit du rocher)* | `MNT_Lit_Rocheux.tif` *(après soustraction avec swissALTI3D)* | swisstopo — [geo.admin.ch](https://www.swisstopo.admin.ch/fr/modele-du-toit-du-rocher-swissbedrock) | Open Government Data (OGD) | Octobre 2026 | Raster $10\text{ m}$ |
| **swissALTI3D** *(Modèle numérique de terrain)* | `MNT_Lit_Rocheux.tif` & fond d'ombrage | swisstopo — [geo.admin.ch](https://www.swisstopo.admin.ch/fr/modele-altimetrique-swissalti3d) | Open Government Data (OGD) | Octobre 2026 | Raster $2\text{ m}$ / $10\text{ m}$ |
| **Inventaire des glaciers suisses (SGI)** | `source_glaciers_polygones` | GLAMOS / swisstopo — [glamos.ch](https://www.glamos.ch/fr/downloads) | CC BY 4.0 / OGD | Octobre 2026 | Vecteur $1:10\,000$ |
| **swissTLM3D 2026** *(Hydrographie & Conduites)* | `source_swisstlm3d_2026_lv95_...` (`fliessgewaesser`, `stehendes_gewaesser`), `source_conduites_hydro_tlm3d`, `source_conduites_dixence`, `source_lacs_retenue_dixence` | swisstopo — [swisstopo.admin.ch](https://www.swisstopo.admin.ch/fr/modele-topographique-du-paysage-swisstlm3d) | Open Government Data (OGD) | Octobre 2026 | Vecteur $1:10\,000$ |
| **Statistique des aménagements hydroélectriques (WASTA 2025)** | `source_2025_statistik_der_wasserkraftanlagen`, `source_infrastructures_grande_dixence`, `source_masque_complexe_dixence` | OFEN — [bfe.admin.ch](https://www.bfe.admin.ch/bfe/fr/home/approvisionnement/statistiques-et-geodonnees/geoinformation/geodonnees/eau/statistique-des-amenagements-hydroelectriques.html) | Open Government Data (OGD) | Octobre 2026 | Vecteur national |

### 5. Organisation du GeoPackage (`projet_dixence.gpkg`)
Toutes les données vectorielles sont regroupées dans un unique fichier **`projet_dixence.gpkg`** (SCR : **EPSG:2056**), structuré en quatre groupes :
* **`source_*` :** Couches vectorielles brutes et extraites du complexe (`source_masque_complexe_dixence`, `source_glaciers_polygones`, `source_2025_statistik_der_wasserkraftanlagen`, `source_infrastructures_grande_dixence`, `source_conduites_dixence`, `source_conduites_hydro_tlm3d`, `source_lacs_retenue_dixence`, `source_swisstlm3d_2026_lv95_*`).
* **`temp_*` :** Couches intermédiaires issues des étapes de polygonisation et de statistiques zonales.
* **`input_lacs_analyse` :** Jeu de données d'analyse nettoyé ($N = 93$ entités, $\text{altitude} \ge 1000\text{ m}$, $\text{profondeur} > 2\text{ m}$) produit par le Modeleur graphique QGIS (`chaine_pretraitement_dixence.model3`).
* **`results_lacs_predictions` :** Résultats finaux exportés par ce notebook (`Surface_pred_m2`, `Residu_log`, `IP95_inf_m2`, `IP95_sup_m2`).

### 6. Instructions pour reproduire le notebook
1. **Prérequis fichiers :** Placer ce notebook (`analyse_lacs_dixence.ipynb`) et le fichier `projet_dixence.gpkg` dans le même dossier local.
2. **Environnement Python :** Installer les bibliothèques listées dans `requirements.txt` (`pip install -r requirements.txt`).
3. **Exécution complète :** Lancer **Kernel / Exécution $\rightarrow$ Restart & Run All**. Le script charge les données via un chemin relatif, ajuste la régression linéaire multiple avec une graine fixe (`RANDOM_STATE = 42`), génère les figures dans le sous-dossier `figures/` et met à jour la couche `results_lacs_predictions` dans `projet_dixence.gpkg`.
