# Travaux pratiques de vision par ordinateur

Ce dépôt rassemble quatre travaux pratiques consacrés au traitement et à l’analyse d’images. Les exercices sont présentés dans des notebooks Jupyter et accompagnés, selon le TP, de sujets PDF, d’images d’entrée et de résultats.

## Contenu

| Dossier | Thème | Notebooks et ressources |
| --- | --- | --- |
| [`TP/TP1/`](TP/TP1/) | Traitement d’images : lecture et sauvegarde dans différents formats, espaces de couleur, histogrammes, rehaussement du contraste, égalisation et filtrage du bruit. | [`TP1_traitement_images.ipynb`](TP/TP1/TP1_traitement_images.ipynb), `TP1.pdf`, dossier `images/` et résultats dans `sorties/`. |
| [`TP/TP2/`](TP/TP2/) | Segmentation : seuillage global, adaptatif et d’Otsu, segmentation par canal, k-means et détection de contours (Sobel, Canny, Laplacien). | [`TP2_EL-MENHI-IKRAM.ipynb`](TP/TP2/TP2_EL-MENHI-IKRAM.ipynb), `TP2.pdf`. |
| [`TP/TP3/`](TP/TP3/) | Morphologie mathématique : érosion, dilatation, ouverture, fermeture et éléments structurants, avec une application à l’analyse de globules rouges. | [`TP3_morphologie.ipynb`](TP/TP3/TP3_morphologie.ipynb), `TP3.pdf`, `globules.png`. |
| [`TP/TP4/`](TP/TP4/) | Analyse de texture avec les descripteurs GLCM et LBP, comparaison de textures et classification d’une image. | [`TP4_texture.ipynb`](TP/TP4/TP4_texture.ipynb), `TP4.pdf`. |

## Prérequis

- Python 3
- Jupyter Notebook ou JupyterLab
- Les bibliothèques Python utilisées par les notebooks :
  - NumPy, pandas et SciPy
  - OpenCV (`opencv-python`)
  - Matplotlib
  - Pillow
  - scikit-image

Installation des dépendances :

```bash
python -m pip install jupyter numpy pandas scipy opencv-python matplotlib pillow scikit-image
```

## Utilisation

Depuis la racine du dépôt, lancez Jupyter :

```bash
jupyter notebook
```

Ouvrez ensuite le notebook voulu dans son dossier, de `TP/TP1/` à `TP/TP4/`, et exécutez les cellules dans l’ordre. Certains notebooks utilisent des images fournies dans leur dossier ; conservez la structure des dossiers afin que les chemins d’accès aux fichiers restent valides.

Les fichiers PDF associés à chaque TP contiennent les sujets. Les images générées ou exportées dans le cadre du TP1 se trouvent dans `TP/TP1/sorties/`.