# I.	INTRODUCTION

Dans le cadre de notre première année du cycle ingénieur, il nous est demandé de réaliser un projet sur l’utilisation de l’algorithme Minimax et si possible de l’améliorer avec un élagage alpha-beta qui est un algorithme en intelligence artificielle dans le large du terme utilisé dans les jeux avec adversaires donc le but sera de réussir à gagner une partie. Cela ne se résout pas forcément par une victoire, tout dépend de l’adversaire qu’on a en face de soi. Parmi les différents jeux avec adversaire nous avons le jeu de TIC TAC TOE, Puissance 4, Dames chinoise et etc. Par la suite je présenterais le sujet de ce rapport et j’expliquerais les démarches utilisées pour résoudre le problème.

# II.	PROBLEMATIQUE & CONTEXTE

## a.	CONTEXTE

Il nous est demandé pour ce projet d’implémenter l’algorithme Minimax avec élagage dans un jeu de type alignement de case plus précisément dans un jeu de TIC TAC TOE avec un plan d’ordre 12 donc le but est d’aligner 4 pions similaires quel que soit la position dans la Map. Comme illustre le schéma suivant :
![](https://image.flaticon.com/icons/png/512/518/518272.png)
 

## b.	PROBLEMATIQUE

Nous avons plusieurs façons de résoudre   ce problème, mais il nous a été imposé des limites qui sont d’utiliser l’algorithme Minimax avec son amélioration alpha-beta, d’éviter d’utilisation des dictionnaires de coups qui sont souvent utilisé dans les heuristique Q-Learning qui permettent d’utiliser un apprentissage en profondeur a fin de résoudre le problème plus rapidement.
# III.	PLAN D’ACTION

L’algorithme minimax est une solution pour résoudre ce problème mais pour des contraintes de temps nous avons décidé de suivre les étapes suivantes.

## a.	Le parcours de la matrice

L’algorithme minimax prend beaucoup de temps pour trouver une solution dans un ordre 3, du coup, nous avons décidé pour un ordre 12 de travailler avec un minimax d’ordre 4 pour choisir une zone critique, c’est-à-dire je parcours ma matrice d’ordre 12 en ordre 4 et je recherche la matrice d’ordre 4 ayant besoin d’une intervention soit pour gagner soit pour bloquer, soit pour créer une stratégie
## b.	La sélection de la zone critique 

Si je commence la partie, j’initialise le jeu en choisissant la matrice d’ordre 4 qui se trouve au milieu de la matrice d’ordre 12 et je joue au milieu de la matrice, c’est-à-dire (2, 2).  Si c’est le joueur qui a commencé, je ne vais pas jouer dans sa matrice d’ordre 4 car il n’y a pas de risque, du coup je choisi d’établir une stratégie dans une autre matrice d’ordre 4. 

## c.	L’élagage alpha-bêta 

Choisir d’amélioré notre algorithme en utilisant l’élagage alpha-bêta revient à minimiser le plus possible le parcours de notre en limitant les cas qui ne sont pas utile de visiter
## d.	Ma profondeur 
Le nombre de nœuds parcouru représente ma condition d’arrêt, c’est-à-dire j’ai limité le nombre de fois que mes algorithme minimax s’appelle j’ai fixé à 100 fois.  
## e.	La fonction Fitness

J’utilise une fonction Fitness pour attribuer un poids à chaque action jouer et grâce à mes fonctions min et max, je choisi la bonne action à effectuer

 
