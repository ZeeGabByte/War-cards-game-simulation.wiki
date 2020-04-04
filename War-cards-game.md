# Welcome to the War-cards-game-simulation wiki!


## Legend:
[coming soon]

## Warning!
- make sure to check all the files's path and change them if needed.
- assurez-vous de vérifier le chemin de tous les fichiers et les changer si nécessaire.

## Règles:
- Le jeu s'effectue au tour par tour. Chaque joueur a devant lui son paquet de carte face cachée, il ne peut ni regarder ses cartes ni modifier leur ordre dans le paquet.
### Déroulement d'un pli:
- chaque joueur retourne sa première carte
- le joueur dont la carte est de plus forte valeur gagne le pli et récupère les deux cartes
- si les cartes sont de même valeurs alors il y a une escarmouche.
- déroulement d'une escarmouche: les joueurs posent n cartes face cachée(s) (classiquement n=1 ou plus rarement n=0) puis un pli classique est rejoué
- fin du jeu: Le jeu s'arrête quand un des joueur n'a plus de cartes. Ce joueur à alors perdu. Si un joueur n'a plus assez de cartes pour finir une escarmouche engagée alors il y a plusieurs possibilités. Il peut être déclaré perdant (pat_victorieux). Il peut y avoir égalité (pat). Ou, le joueur n'ayant plus de cartes va tirer des cartes pour finir l'escarmouche dans le jeu de son adversaire. Enfin, si les deux joueurs n'ont plus de cartes en même temps, alors c'est une escarmouche ultime. 

## Liste des versions possibles:
- pat (lorsqu'une escarmouche arrive et qu'un joueur n'a plus de cartes, il y a égalité).
- pat_victorieux (lorsqu'une escarmouche arrive et qu'un joueur n'a plus de cartes, il a perdu)
- tirage (lorsqu'une escarmouche arrive et qu'un joueur n'a plus de cartes, le joueur qui a le moins de cartes tire une carte chez l'autre).

## Reprise des cartes:
- p (une carte du perdant, une carte du vainqueur, une carte du perdant, une carte du vainqueur...).
- v (une carte du perdant, une carte du vainqueur, une carte du perdant, une carte du vainqueur...).
- alea (les cartes dans un ordre aleatoire).
- paquet (on reprend les cartes posé dans un pli par un joeur puis celle posé par l'autre ; combinable avec les versions précédentes).
	
## Vocabulaire:
- escarmouche: événement nommé bataille (quand deux cartes de même valeur se confrontent) dans le jeu de carte appelé bataille.
- escarmoucheDepth: nombre de carte engagé dans une escarmouche par joueur moins une une carte par joueur.
- pli ou trick: nombre de fois que les cartes sont ramassées (après un pli simple (deux cartes de valeurs différentes) ou après une escarmouche quelque soit l'escarmoucheDepth). Trick est toujours utilisé au singulier sauf pour les prints.
- deck: paquet de cartes. ex: jeux de départ du joueur 1, cartes utilisées pour la distribution, ...
- pat: quand une escarmouche survient et que l'un des joueurs ou les deux n'a plus assez de cartes pour jouer.
- escarmouche à sec: l'un des deux joueur ou les deux n'ont plus assez de cartes pour jouer l'escarmouche.
- escarmouche ultime: les deux joueurs n'ont plus assez de cartes pour jouer l'escarmouche.
- bataille ultime: lorsque la partie est constitué d'une unique escarmouche ultime.
	
## Nom des fonctions:
- escarmouche: simule une escarmouche.
- distribute: distribue les cartes au début du jeu.
- redistribute: remet les cartes jouées lors d'une escarmouche dans le jeu du vainqueur.
- tirage: permet de tirer une carte depuis le jeu qui gagne vers celui qui perd quand un escarmouche à sec arrive.


## Données collectées:
- nombre de plis
- vainqueur
- jeu de base
- [nombre d'escarmouche]
- [profondeur des batailles]

## Cython:
- to use cython (Main_MultiProcess_Cython.py) you need to compile CythonModule.py (with the setup.py file)
- to use cython with one thread: set the number of threads to 1 when running the program

## Divers:
- soit n le nombre de cartes différentes, on a 4n cartes.
- le paquet: {0, 0, 0, 0, 1, 1, 1, 1, ..., ..., ..., ..., n-1, n-1, n-1, n-1, n, n, n, n}.
- ici on joue avec n = 13 soit un jeu de 52 cartes (sauf précision).
- au début du jeu chaque joueur a 2n cartes.
- soit la suite (Un) defini pour n ∈ N associant a n le nombre de jeux de départs possible, on a U(n) = (2n)!/(2^n) + [(4n)!/(4!)n - (2n)!/(2^n)]/2 = [(4n)!/((4!)^n) + (2n)!/2^n]/2
- nb_pli est la variable aléatoire égale au nombre de plis.

## Bibliographie:
- ["La bataille enfin analysée", Jean-Paul Delahaye & Philippe Mathieu, Pour la science, septembre 1995, pp. 100-103](http://www.lifl.fr/~jdelahay/pls/1995/030.pdf)

## Pourcentage de bataille en fonction du nombre de plis (pat_p) (ou loi de probabilité de la variable aléatoire Nb_pli):
![](https://cdn.discordapp.com/attachments/221930874952744960/312821852072312844/figure_1.png)
![](https://cdn.discordapp.com/attachments/221930874952744960/312821856883441666/figure_1-1.png)
