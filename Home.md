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
* Vitalité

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

## Généralités

Lors d'un scan d'un code barre, il y a 2 possibilités:
* soit le code n'est pas connu, dans ce cas, un item lui est attribué de manière aléatoire
* soit le code a déjà été scanné par quelqu'un, dans ce cas, le même item est donné au joueur

Une fois un scan effectué, on enregistre en base l'association code / item.
Un item associé ne sera plus ensuite considéré dans le tirage aléatoire.

Malgré tout, on ne rend pas complétement unique cette association.
Un item pourra être associé à X code barres.
La multiplicité des codes barre, et le nombre limité d'items accessibles, font qu'une fois associé,un item pourrait devenir très dur à récupérer.
Pour chaque code de barre non connu, on émettra la possibilité (20%?) de l'attribuer à un item déjà connu.

Lors du scan d'un code, le joueur affecte un nom pour pouvoir le retrouver dans sa bibliothèque.
Lors d'un scan d'un code, on enregistre dans une table si le joueur a déjà scanné ce code ou non.
Lors d'un scan, on vérifie si le joueur a déjà scanné ce code ou non, et on lui demande confirmation pour continuer (soit c'est une erreur, le joueur annule son action, soit c'est une volonté, pour récupérer des ingrédients par exemple).

## Scan dépendant de la classe du joueur

Afin d'améliorer l'expérience utilisateur, et éviter une certaine frustration lors du scan d'un code, je prends le parti pris, de rendre plus équitable le scan d'un code.
Effectivement, lorsqu'un joueur scan un code, selon sa classe, le code atttribuera un objet qui sera plus ou moins lié à la classe du joueur.
Pour une arme, le guerrier récupérera une épée, et pas un arc, ou une baguette.
Le jeu se voulant casual, et ne possédant pas un système de drop à volonté, qui permettrait de faire un tri suffisant pour récupérer le bon équipement, il faut que les objets soient plus ciblés.

Comme conséquence, un code barre pourra être associé à un objet différent selon la classe d'appartenance du joueur.
Si un code barre a été scanné par un guerrier, il sera considéré comme vierge, par un rodeur par exemple.


## Récompenses de scan

Un code barre peut adresser 4 niveaux de rareté:
- courant
- peu courant
- rare
- legendaire

Le joueur peut scanner à part égale soit un plan soit un objet.

## Cas 1 : le scan d'objet

Les objets pouvant être adressés sont:
* une arme : 25%
* une armure : 25%
* un bijou : 15%
* une potion : 13%
* un stack d'ingrédient : 5%
* un compagnon : 2%
* un sort/skill : 15%

Pour chaque item, un niveau de rareté est ensuite établi.
Common : 50%
Uncommon : 30%
Rare : 15%
Epic : 5%

### Arme/armure/bijoux

Commun : 1 socket
Uncommun : 2 sockets
Rare : 3 sockets
Epic : 4 sockets

### Stack d'ingrédients

Commun : 50 ingrédients communs
Uncommun : 30 ingrédients uncommun
Rare : 20 ingrédients rares
Epic : 10 ingrédients épublic

### Compagnons

Il existe deux types de compagnon
* animal
* humain

#### Animal

Le niveau de rareté impacte le type d'animal qu'il est possible de récupérer (ex: un rat en commun, un dragon en légendaire).
L'animal n'est pas contrôlable. Il agit selon ses propres caractéristiques.
Il monte de niveau comme le joueur. Il possède ses caractéristiques propres, voire des compétences propres.

option: on peut imaginer 2 modes pour un pet : aggressif et passif.

#### Humain

Le niveau de rareté impactera la classe de personnage ou son niveau de départ.
Le compagnon humain est contrôlé comme le personnage principal.
Il possède ses propres slots d'équipements, ses propres caractéristiques, ses propres compétences/sorts.
Il est en tout point comparable au personnage.

#### Mort d'un compagnon

A préciser

### Sort:

Les sorts sont catégorisés en rareté également (sort mineur, sort majeur, ....)

### Potion

Common : potion de soin / mana
Uncommon : Common + 1 socket
Rare : autres types de potion
Epic : rare + socket

## Cas 2 : le scan de plan

Le joueur pourra récupérer un certain nombre d'éléments identiques aux items
* plan d'arme 20%
* plan d'armure 20%
* plan de bijou 10%
* plan de potion 5%
* plan de socket d'arme 15%
* plan de socket d'armure 15%
* plan de socket de bijou 10%
* plan de socket de potion 5%




# Crafting

Le joueur doit posséder un plan en premier lieu.
Il choisit alors le type d'objet qu'il souhaite crafter potion ou equipement.

L'interface propose au joueur de sélectionner un plan.
Selon le plan, l'interface proposera de 0 à 4 slots supplémentaires, pour apporter des plans d'emplacement complémentaires.

L'interface présentera en bas, la liste des ingrédients nécessaires en prenant en compte, le plan principal et la somme des plans d'emplacements supplémentaires.
A ce moment, le jeu vérifiera dans l'inventaire du joueur s'il a tout ou partie de chaque ingrédient nécessaire pour crafter l'objet.
L'interface montrera le nombre d'ingrédient possédés versus le nombre d'ingrédients nécessaires.

Le bouton forger ne sera accessible que si toutes les conditions sont requises.


### Ingrédients

Les ingrédients ne sont pas soumis à un niveau de rareté. La rareté des plans est un élément suffisant.
Par contre, selon l'item, le nombre d'ingrédients requis sera plus ou moins important.

**Ingrédients d'équipement**

* Metal
* Fleur de glace
* Fleur de feu
* Rubis
* Saphir
* Emeraude


**Ingrédients pour les potions**

* Fleur rouge
* Fleur bleue


# Sorts/Competences

Les sorts s'acquièrent aussi par acquisition de scan.
Les sorts sont également soumis à des niveaux de rareté.
En rescannant un même sort, le joueur peut augmenter le niveau d'un sort.
Un sort ne peut pas dépasser le niveau d'un joueur.

Un joueur peut équiper jusque 4 sorts.






