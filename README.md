# Bienvenue dans My Bouncing Box

## Tâche
Le but est de reproduire le célèbre économiseur d'écran de Windows « Bounce » : une boîte bleue qui se déplace en diagonale sur un fond noir et rebondit sur les bords de l'écran.

La boîte doit afficher le login Qwasar en minuscules. Le point (0, 0) est en haut à gauche de l'écran. Chaque fois que la boîte touche un bord, elle change de direction sur cet axe. La difficulté : tout faire en JavaScript, sans modifier le HTML, sans canvas ni jQuery, avec 2 à 3 rebonds en moins de 40 secondes.

## Description
J'ai résolu l'exercice en JavaScript :
1. Je récupère la boîte avec `document.getElementById` et je remplace son texte par mon login.
2. Je garde sa position dans `x` et `y`, et sa vitesse dans `dx` et `dy` (40 pixels par déplacement).
3. Avec `setInterval`, toutes les 0,3 seconde :
   - je calcule les limites de l'écran avec `window.innerWidth` et `window.innerHeight`, moins la taille de la boîte ;
   - j'ajoute `dx` à `x` et `dy` à `y` ;
   - si la boîte dépasse un bord, je la remets sur le bord et j'inverse la direction (`dx = -dx` ou `dy = -dy`) ;
   - je mets à jour `left` et `top` de la boîte.

## Installation
Aucune installation nécessaire. Il suffit d'un navigateur web.

## Utilisation
Ouvrez index.html dans un navigateur. La boîte bleue se met à rebondir sur les bords de l'écran.

### L'équipe
DOUANLA FOPA Junior
