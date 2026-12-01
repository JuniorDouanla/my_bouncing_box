# Welcome to My Bouncing Box
***

## Task
Reproduire l'écran de veille Windows « Bounce » : une boîte se déplace en diagonale et change de direction à chaque fois qu'elle touche un bord de l'écran, uniquement en JavaScript (sans canvas, sans jQuery, sans modifier le HTML).

## Description
Le script récupère la div avec `getElementById` et y affiche mon login. Toutes les 300 ms, `setInterval` déplace la boîte de 40px en x et en y. Quand elle atteint un bord, la direction concernée s'inverse (dx ou dy). La position est appliquée avec `style.left` et `style.top`.

## Installation
Aucune installation nécessaire.

## Usage
Ouvrir `index.html` dans un navigateur : la boîte rebondit automatiquement.
```
open index.html
```

### The Core Team
DOUANLA FOPA Junior


<span><i>Made at <a href='https://qwasar.io'>Qwasar SV -- Software Engineering School</a></i></span>
<span><img alt='Qwasar SV -- Software Engineering School's Logo' src='https://storage.googleapis.com/qwasar-public/qwasar-logo_50x50.png' width='20px' /></span>
