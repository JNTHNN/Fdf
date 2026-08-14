# FdF - Fil de Fer

**FdF** (Fil de Fer) est un projet graphique de l'École 42.
Le but de ce projet est de créer un programme capable de représenter graphiquement un modèle en "fil de fer" (Wireframe) en 3D à partir d'une carte topographique en 2D (une grille d'altitudes).

Le programme utilise la **MiniLibX** (une mini librairie graphique interne à l'école) pour ouvrir une fenêtre, gérer les événements clavier/souris et dessiner les pixels à l'écran. 

## 🗺️ Le principe

L'exécutable prend en paramètre un fichier avec l'extension `.fdf`. Ce fichier contient une grille de valeurs.
Exemple :
```
0 0 0 0 0
0 2 3 2 0
0 0 0 0 0
```
Chaque nombre correspond à l'altitude (axe Z) d'un point à une coordonnée (X, Y) donnée.
Le programme convertit ensuite ces coordonnées 3D (X, Y, Z) en coordonnées 2D isométriques pour les afficher sur l'écran en reliant chaque point à ses voisins (droite et bas) grâce à l'algorithme de tracé de segment de **Bresenham**.

## 🚀 Utilisation

Pour compiler le projet, exécutez la commande :
```bash
make
```

Pour lancer le programme :
```bash
./fdf maps/42.fdf
```
*(Remplacez `maps/42.fdf` par le fichier de votre choix).*

## 🛠️ Gestion des erreurs et de la mémoire

Ce dépôt intègre une version sécurisée :
- Parsing sécurisé pour ne pas crasher si un fichier vide est fourni (`Segfault` évité).
- Allocations mémoires (`malloc`) calculées précisément pour la taille de la grille, évitant tout Buffer Overflow.
- Librairie `Libft` patchée contre les déréférencements de pointeurs nuls (`ft_split`, `ft_strtrim`).
- Vérification stricte de l'extension `.fdf`.