# Étude numérique de la conduction thermique dans une paroi plane avec Python

## 1. Présentation du projet

Ce projet consiste à résoudre un problème physique de conduction thermique à travers une paroi plane en utilisant le langage Python.

L'objectif est d'utiliser la programmation orientée objet (POO) pour représenter le système physique et effectuer les calculs numériques nécessaires.

## 2. Description du problème physique

On considère une paroi plane homogène d'épaisseur L, dont les deux faces sont maintenues à des températures différentes.

On suppose que :
- Le transfert thermique est unidimensionnel.
- Le régime thermique est permanent.
- La conductivité thermique est constante.
- Il n'y a pas de génération de chaleur à l'intérieur de la paroi.

Le programme permet de déterminer la répartition de la température dans la paroi ainsi que le flux thermique.

## 3. Données du problème

- Épaisseur de la paroi : L = 0,10 m
- Température à gauche : Tg = 100 °C
- Température à droite : Td = 20 °C
- Conductivité thermique : k = 0,8 W/(m·K)
- Nombre de subdivisions : N = 10

## 4. Méthode numérique

Le calcul des températures est réalisé par une méthode itérative.

Le programme commence par fixer les températures aux deux extrémités de la paroi. Ensuite, il calcule progressivement les températures aux points intérieurs jusqu'à atteindre la tolérance de précision définie dans le programme ou la limite d'itérations.

## 5. Programmation orientée objet

Le programme est organisé autour d'une classe appelée `ConductionThermique`.

Cette classe contient les attributs qui représentent les données physiques du problème :
- L'épaisseur de la paroi.
- Les températures aux deux extrémités.
- Le nombre de subdivisions.
- La conductivité thermique.
- Le pas spatial.

Elle contient également les méthodes suivantes :

- `__init__()` : initialise les attributs de l'objet.
- `calculer_temperatures()` : effectue le calcul numérique des températures.
- `afficher_resultats()` : affiche les positions et les températures obtenues.
- `calculer_flux()` : calcule le flux thermique.

Un objet de la classe est ensuite créé pour réaliser les calculs.

## 6. Résultats obtenus

L'exécution du programme permet d'obtenir la température en chaque point de la paroi, le nombre d'itérations et le flux thermique.

Pour les données choisies, le flux thermique calculé est de 640 W/m².

La température diminue progressivement de la face chaude vers la face froide.

## 7. Conclusion

Ce projet permet d'appliquer les notions fondamentales de la programmation orientée objet en Python à un problème de physique. Il montre comment organiser un programme à l'aide d'une classe, de ses attributs et de ses méthodes, afin de réaliser des calculs numériques et d'obtenir des résultats physiques.
