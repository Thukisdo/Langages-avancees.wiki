# Utilisation de GDB
GDB est un outil de debug. Il permet, entre autre, de pouvoir étudier le comportement d'un programme, et ainsi
trouvez des bugs.

Au lieu de vous expliquer tout ce qu'il peut faire, je préfère vous montrer un exemple concret.

# Exemples
Les exemples seront de difficulté croissante, et montreront à chaque fois une nouvelle feature de GDB.
_Pour utiliser GDB, ne pas oublier de compiler avec **-g** ! Sinon, votre GDB risque d'étre imprécis, voir de ne
pas fonctionner du tout !_
## Exemple 1
Prenez le programme suivant :
```cpp
// exemple1.cpp
int main() {
    int a = 0;
    int* b = 0;
    std::cout << *b;
    return 0;
}
```
```
$ ./exemple1
Erreur de segmentation (core dumped)
```
Normalement vous devriez être capable de trouver l'erreur vous-mêmes !

Mais regardons ce que dit GDB:
```bash
$ gdb ./exemple1
gdb> run
Program received signal SIGSEGV, segmentation fault.
0x000000000401171 in main () at exemple1.cpp:6
6               std::cout << *b;
```
Pour lancer gdb, on doit préciser le nom du programme à démarrer. Ici, `./exemple1`. Il faut ensuite utiliser la commande
`run` pour lancer l'éxecution.

* La premiere ligne nous indique qu'il s'agit d'un segfault ! Déjà, on sait que c'est un problème de pointeur.
* La deuxième ligne nous indique le nom de la fonction posant problème, ici c'est `main()` a la ligne 6
* La troisième ligne nous montre l'éxecution causant le crash.

Vu qu'on cherche un segfault et donc un problème de pointeur, on sait que le problème vient de `b` ! En effet, on l'initialise
a 0 juste avant, on déréférence donc un pointeur `NULL` ! Problème résolu

## Exemple 2

Ce programme est déjà plus intéressant. Si vous l'executez sur votre machine, il ne crashera pas tout le temps.
Pourtant, je vous le certifie, il y a bien une erreur dedans !
```cpp
// exemple2.cpp
void fonction(int* tableau, int index)
{
    tableau[index] = tableau[index - 1] + tableau[index + 1];
}



int main() {
    int* tableau = new int[200];
    for (int i = 0; i < 200; i++)
        tableau[i] = i;

    for (int i = 1; i < 200; i++)
        fonction(tableau, i);

    for (int i = 0; i < 200; i++)
        std::cout << tableau[i] << " ";
    delete[] tableau;
    return 0;
}
```
```bash
$ ./exemple2
Erreur de segmentation (core dumped)
```
Encore un segfault ! Ca fait beaucoup la non ?


Bon, certains d'entre vous on peut être déjà trouver l'erreur mais il faut avouer que c'est déjà plus dur que l'exercice
d'avant ! Surtout que le programme ne segfault pas tout le temps...

On a deux choix : essayer de trouver ou le programme segfault a l'ancienne (en plaçant des std::cout par exemple), ou laisser
GDB nous le dire :
```bash
$ gdb ./exemple2
gdb> run
Program received signal SIGSEGV, segmentation fault.
0x000000000502151 in fonction (tableau=0x416eb0, index=199) at exemple2.cpp:6
6               tableau[index] = tableau[index - 1] + tableau[index + 1];
```
Bon, déjà on sait que c'est une erreur de pointeur (segfault). Vu qu'on utilise des tableaux, on peut en déduire que c'est
un problème d'index.

Dans la deuxième ligne, on peut voir `in fonction (tableau=0x416eb0, index=199)`. GDB nous indique les paramètres de la fonction
qui a fait crash ! Bon, déjà on voit que l'adresse de tableau _semble_ correcte : on n'a pas de pointeur `NULL`.

On voit qu'index vaut 199 : le tableau fait 200 de taille, donc pour l'instant tout va bien.
Par contre, on voit que dans la ligne qui segfault, on fait `tableau[index + 1]`, soit `tableau[200]` !
On a trouvé notre erreur !

```cpp
int main() {
    ...
    for (int i = 1; i < 199; i++) // <----- on va un cran moin loin !
        fonction(tableau, i);
    ...
}
```
```bash
$ ./exemple2
0 2 5 9 14 20 27 ... 19899 199
```

***

    Pour ceux qui se demandent, le programme ne crash pas tout le temps car le segfault n'est pas trés "grand", et donc souvent
    indetecté par l'OS. On va 1 case trop loin, on est donc souvent encore sur la mémoire de notre programme,
    on empiete pas encore sur le voisin, ce qui nous ferait crasher a coup sur !

## Exemple 3

Le programme suivant ne crash pas, mais boucle a l'infini !

```cpp
int main() {
    for (int i = 0; i < 100; i++)
    {
        for (int j = 0; j < 100; i++)
        {
            std::cout << j * i;
        }
    }
    return 0;
}
```
```bash
$ ./exemple3.cpp
000000000 ... 000000 ...
```
En plus, il ne produit pas les résultats attendu...

Cette fois-ci, le programme ne crash pas. Comment va-t-on faire pour savoir ou est l'erreur ? GDB ne va pas crash ?

Il est possible d'interrompre l'execution de GDB avec ^C (ctrl + C sur la plupart des terminaux).

```bash
$ gdb ./exemple3
gdb> run
000000 ... 00000^C
Program received signal SIGINT, Interrupt.
0x00007ffff7b84537 in write () from /lib64/libc.so.6
```
Bon, déjà GDB nous dis où on est. Par contre, on peut voir que l'interruption a eu lieu en plein milieu d'un appel a
write(), qui est une fonction de la librairie standard. Donc on n'est pas vraiment avancé. On va utiliser `backtrace` pour voir
comment on a fini ici.
```bash
gdb> backtrace
# 0 0x00007ffff7b84537 in write() from lib64/libc.so.6
# 1 ...
# 8 0x0000000000040118b in main () at exemple3.cpp:12
```
`backtrace` affiche la `pile d'appel` autrement dit, toutes les fonctions qui ont été appelé jusqu'a maintenant.

On voit que `l'interruption` a eu lieu a la ligne 12 du main. J'aimerais bien voir ce qui se passe ligne 12 !
```bash
gdb> break exemple3.cpp:12
gdb> run
The program being debugged has been started already.
Start it from the beginning? (y or n) y

Breakpoint 1, main () at exemple3.cpp:12
12                   std::cout << j * i;
```
J'ai mis un `breakpoint` (point d'arret) a la ligne 12 `de exemple3.cpp`, puis j'ai redémarré le programme depuis le début !
Lorsque que GDB va arriver a un `breakpoint`, il va mettre le programme en pause.
(Il est possible d'avoir plusieurs breakpoint a la fois)

```bash
gdb> info local
i = 0
j = 0
```
J'affiche les variables `locales`, pour essayer de voir ce qui ne marche pas. Ici on est à la première itération de la boucle,
rien d'anormal.

A cause du `break`, GDB est passé en mode ligne par ligne. Je peux redémarrer avec `gdb> continue`, mais ici je veux voir
comment mon programme évolue :
```bash
gdb> next
10          for (int j = 0; j < 100; i++)
gdb> // On appuie sur "entrée" pour réutiliser la derniere commande
Breakpoint 1, main () at exemple3.cpp:12
12                   std::cout << j * i;
gdb> info local
j = 0
i = 1
```
En mode ligne par ligne, `next` permet de passer a la ligne suivante.
GDB nous signale de nouveaux le `breakpoint`.

En affichant les locales, on voit que `i` a augmenté de 1 ! Pourtant la boucle porte sur `j` !

```
// exemple3.cpp
10          for (int j = 0; j < 100; i++) // <---- On incrémente i et non j !
```

On a trouvé le problème !

```
// exemple3.cpp
10          for (int j = 0; j < 100; j++)
```
```bash
gdb> q
A debugging sessions is active.
Quit anyway (y or n) y

$ make
$ ./exemple3
00000000000000...1288118910
```
## Exemple 3 bis

Nous allons reprendre le meme programme qu'avant, avec une modification :

```cpp
//exemple3bis.cpp
#include <fonction.hpp>
int main() {
    for (int i = 0; i < 100; i++)
    {
        for (int j = 0; j < 100; j++)
        {
            fonction(i*j);
        }
    }
    return 0;
}
```
```bash
$ ./exemple3bis
Erreur de segmentation (core dumped)
```
Après avoir utilisé GDB, j'ai trouvé que le segfault a lieu dans `fonction()`.

Cependant (pour l'exemple), je n'ai pas accès a `fonction.hpp` ni `fonction.cpp`. Comment faire ? Peut-être que le mode
ligne par ligne de GDB peut m'ader ?

```bash
$ gdb ./exemple3bis
gdb> break 17 // identique a break exemple3bis.cpp:17
gdb> run
Breakpoint 1, main () at exemple3bis.cpp:13
17	    f(i*j);
gdb> step
f (a=0) at fonction.cpp:7
7       int* b = 0;
```
Ici, au lieu d'utiliser `gdb> next`, qui nous ferait passer a la ligne suivante, on utilise `gdb> step`, qui nous fait
rentrer **dans** la ligne.

On peut voir qu'on est a la ligne 7 de fonction.cpp ! On va pouvoir étudier la fonction !

```bash
gdb> step
f (a=0) at fonction.cpp:7
7       int* b = 0;
gdb> backtrace
# 0 f(a=0) at fonction.cpp:7
# 1 0x0007489 in main () at exemple3bis.cpp
gdb> info local
b = 0x0
gdb> info args // affiche les arguments de la fonctions
a = 0
gdb> next
8       std::cout << *b;
```

On peut afficher des informations avec `backtrace`, `info local`, et `info args`.
On arrive à la ligne `std::cout << *b` !
Bon, on connait tous le problème, C'est le meme que l'exemple 1.

## Afficher une variable

Cependant, on va prétendre qu'on ne le sait pas encore, pour voir encore quelque fonctionnalité de GDB

```bash
gdb> print b
$1 = (int *) = 0x0
```
print nous permet d'afficher la valeur d'une variable !

```bash
gdb> print *b
Cannot access memory at adress 0x0
```
Même GDB nous indique que l'adresse mémoire est invalide !

# Utilisations avancées
Si vous avez compris les 3 exemples, vous devriez être capable de debugger n'importe quel programme !
* Si le programme crash, vous lancez GDB pour savoir **où** est le crash
* Puis, vous passez en mode ligne par ligne, et regardez comment évolue votre programme pour savoir où est l'erreur.
* Si vous avez une idée de où est l'erreur, vous utilisez des breakpoints pour voir ce qui vous intéresse !

## Print

La commande `print` permet d'afficher une variable. Cependant, si la variable est un pointeur, elle permet d'afficher son contenu !

Prenons l'exemple d'une liste chainée
### Afficher un pointeur
```cp
// chaine.cpp
struct elem {
    int valeur;
    elem* next;
}
...

// main.cpp
#include "chaine.hpp"

int main() {
    elem* head = create_list({0,1,2,3,4,5,6,7,8,9,10}); // Fonction définis dans chaine.cpp
    for (elem* tmp = head; tmp != nullptr; tmp = tmp->next)
        std::cout << tmp->valeur;
    return 0;
}
```
J'aimerai parcourir ma liste chainée avec GDB !

```bash
$ gdb ./main
gdb> break 7
gdb> run
Breakpoint 1, main () at main.cpp:7
7       return 0;
gdb> info local
head = 0x416eb0
gdb> print *tmp
$1 = {valeur = 0, next = 0x416eb8}
gdb> print *tmp->next
$2 = {valeur = 1, next = 0x416ec8}
gdb> print *tmp->next->next
$3 = {valeur = 2, next = 0x416ed8}
```
### Afficher un tableau
On peut faire pareille avec des tableaux:

```bash
gdb> print monTableauDeChar
$1 = "Je suis un test ! Thukisdo est vraiment trés beau :D"
gdb> print monTableauDEntier
$2 = {1, 2, 3, 4, 5}
```

# **_Pour résumer_**

* GDB permet d'afficher où se trouve un crash
* GDB permet d'executer un programme ligne par ligne
* GDB permet d'afficher la pile d'appel
* GDB permet d'examiner l'évolution d'un programme pour trouver une erreur
* Il est possible d'afficher des valeurs, et le contenu d'un pointeur avec `print`
* Il est possible de mettre plusieurs breakpoints dans le meme programme
* **Il faut compiler avec `-g` pour que GDB marche correctement**

[→ Je passe au C++](https://github.com/Thukisdo/Langages-avancees/wiki/Compilation)
