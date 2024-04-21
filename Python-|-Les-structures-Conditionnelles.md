# Les structures Conditionnelles

***
## La syntaxe d'une structure conditionnelle

une structure conditionnelle est un ensemble de `if` de `elif` **suivi de condition**,

celle-ci peut se terminer par un `else` ou non.

![exemple-if](https://github.com/chamawel/Programmation-2022-2024/assets/109694118/7f3296b1-4534-4680-b363-5ab91435d4b7)

Le **code indenté** ne s’exécute seulement si la `condition = True`



***

## Comparé des valeurs dans une structure conditionnelle

voici les différents moyens de comparé des valeurs.

### l'égalité

* a == b | `a` **est égale** à `b`
* a != b | `a` **est inégale** à `b`

### La grandeur

* a < b  | `a` **est plus petit** que `b`
* a <= b | `a` **est plus petit ou égal** à `b`
* a > b  | `a` **est plus grand** que `b`
* a >= b | `a` **est plus grand ou égale** à `b`





***

## - Exercice 1 - 
![condi-ex1](https://github.com/chamawel/Programmation-2022-2024/assets/109694118/2120771e-da16-4f0e-b7a4-bc29163a2a96)

Dans cet exercice , On demande a l'utilisateur la `quantité de casseroles (INT) ` qu'il souhaite.

* Si la **quantité de casseroles** = `0` le programme se coupe.

* Si la **quantité de casseroles** < `100` le **prix** vaut `50/u`.

* Si la **quantité de casseroles** < `300` le **prix** vaut `45/u`.

* Si on veut plus de `300` le **prix** vaut `40/u`.

***
## - Exercice 2 -
![condi-ex2](https://github.com/chamawel/Programmation-2022-2024/assets/109694118/857734f6-bca6-41ac-a6d6-9ec28f4901a9)

Dans cet exercice, on souhaite déterminer le nombre de racines d'une fonction.

Premièrement, on calcule le `delta` en une fonction. 

Après, on utilise un `if` pour trouver le nombre de racines.
* Si `delta` vaut moins de `0` il n'y a **aucune racine** 
* Si `delta` vaut `0` il y a **une racine**
* Si `delta` vaut plus de `0` il y a **deux racines**

***
## - Exercice 3 -

![condi-ex3](https://github.com/chamawel/Programmation-2022-2024/assets/109694118/8c31396d-fdb4-4a4b-874e-babb1bf70be4)

Dans cet exercice , on demande a l'utilisateur d'**entré l'âge de trois personne**.

Le but est de déterminer **qui est le plus jeune**.

D'abord, on détermine si le joueur **a** est le plus petit grâce à:
`if a < b:`
et
`if a < c:`
Si c'est le cas, **a** est le premier.

Dans le cas contraire, **c** est le premier.

Après on regarde `si b < c` si c'est le cas alors **b** est le premier.

Dans le cas contraire **c** est le premier

