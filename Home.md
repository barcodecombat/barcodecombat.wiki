Welcome to the barcodecombat wiki!


Quelques éléments de gamedesign

Le jeu permet de faire des donjons/zones de plus en plus dur. Cela reprend un peu le concept de faille de Diablo 3.
Le joueur devra crafter afin d'obtenir des potions, des éléments d'armures, ou des armes.
Le joueur pourra aussi concevoir des sorts via des "recettes" de sorcellerie.
Ces plans de craft sont acquis via code barre.

Un code barre donne : 
* un plan
* un lot d'ingrédient
* une recette de sorcellerie

Un joueur peut faire des donjons:
* faire de l'XP
* Récupérer des ingrédients
* Fin de niveau : récupérer le droit de scan 1, 2, ou 3 codes barre

Le but étant d'aller le plus loin possible, avec un tableau de classement.

A définir, si un mode coopératif est souhaitable, et si un mode PvP est à l'ordre du jour.

# Principes de jeu

## Donjon

Chaque donjon a un niveau donné. Chaque donjon est accessible si le précédent a été réussi.

Le joueur peut refaire le donjon autant de fois qu'il le veut.

Un donjon a un coffre final, qui contient un nombre de bons dans une limite déterminée par le niveau du donjon. (donjon niveau 1 --> 2 à 4 bons)
Un bon permet d'obtenir le droit de scanner un code barre.

Un donjon doit être vidé pour faire apparaître le coffre final.

Un donjon contient un nombre de monstres dans une limite déterminée par le niveau du donjon. 
Les monstres ont un niveau adaptés au niveau du personnage.

Le donjon est généré aléatoirement, et comporte un nombre de pièces dans une limite déterminées par le niveau du donjon.

option1 : des loots d'ingrédients se font sur les monstres tués

## Interface de jeu

Le jeu contient :

* une carte des donjons : le joueur peut aller sur n'importe quel donjon quand il le souhaite (dans la limite de ses droits)
* un labo d'artisanant
* une fiche perso : équipement, caractéristiques, sorts
* un coffre contenant : plans, ingrédients, objets
* une interface de scan de code barre
* option 2 : map géolocalisée donnant lieu à des spots pour miner des ingrédients

# Demarrage

Le joueur commence avec un personnage niveau 0.
Le joueur peut choisir la classe de personnage qu'il souhaite jouer. (Version 1 : guerrier).
Selon sa classe, le joueur commence avec un preset (inventaire/caractéristiques) dependant de sa classe.

## Personnage

Le personnage possède quatre caractéristiques principales:
* Force
* Intelligence
* Dextérité
* Intelligence

Le personnage possède 11 slots équipables
* tête
* tronc
* mains
* pieds
* jambes
* oreilles
* coup
* bague main droite
* bague main gauche
* arme main droite
* arme main gauche

# Scanner un code barre

Lors d'un scan d'un code barre, il y a 2 possibilités:
* soit le code n'est pas connu, dans ce cas, un item lui est attribué de manière aléatoire
* soit le code a déjà été scanné par quelqu'un, dans ce cas, le même item est donné au joueur

## Récompenses de scan

Un code barre peut adresser 4 niveaux de rareté:
- courant
- peu courant
- rare
- legendaire

Les objets pouvant être adressés sont:
* armes
* armures
* bijoux
* potions
* compagnon animal
* compagnon humain
* plan de fabrication
* ingrédients
* competences/sorts

## Plans

Le joueur peut récuperer soit un objet avec des caractéristiques aléatoires, soit un plan.
Un plan est soumis également au niveau de rareté.

### Plan d'arme/armure/bijou

Une arme peut contenir jusqu'à 4 emplacements de caractéristiques, dont la caractéristique principale qui concerne les dégats.
La rareté du plan d'arme décide donc du nombre d'emplacement de l'arme, voire de sa caractéristique principale.

### Plan d'emplacement d'arme/armure/bijou

Le joueur peut également récupérer un plan d'emplacement. Le joueur peut alors forcer pour un emplacement donné une caractéristique particulière.
Le plan d'emplacement est soumis également à un niveau de rareté.

### Plan de Potion

La niveau de rareté impacte de plusieurs manières:
* type de potion (certaines potions très spécifiques pour des emplois spécifiques sont plus rares à trouver)
* Caractéristique principale (+ X points de vie pour une potion de vie par exemple)
* Possibilité d'avoir une caractéristique secondaire

## Compagnons

Il existe deux types de compagnon
* animal
* humain

### Animal

Le niveau de rareté impacte le type d'animal qu'il est possible de récupérer (ex: un rat en commun, un dragon en légendaire).
L'animal n'est pas contrôlable. Il agit selon ses propres caractéristiques.
Il monte de niveau comme le joueur. Il possède ses caractéristiques propres, voire des compétences propres.

option: on peut imaginer 2 modes pour un pet : aggressif et passif.

### Humain

Le niveau de rareté impactera la classe de personnage ou son niveau de départ.
Le compagnon humain est contrôlé comme le personnage principal.
Il possède ses propres slots d'équipements, ses propres caractéristiques, ses propres compétences/sorts.
Il est en tout point comparable au personnage.

Mort d'un compagnon

A préciser






