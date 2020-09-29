# Bienvenue sur ma correction des TD d'IN509
Les corrections présentées ici sont réalisées par moi même et ne remplacent pas celle fournit par les profs.

Si vous trouvez des choses étranges ou que vous ne comprenez pas, que vous avez des questions ou vous voulez participez au corrections, vous pouvez me contactez sur discord : **Thukisdo#5080** ou bien m'envoyez un mail a mathys.jam@ens.uvsq.fr


***

Avant toute chose, je tient a préciser que je ne me contenterai pas uniquement des notions vue en cours, et que j'essayerais d'utiliser le c++ tel que je le ferait personnellement.

Vous trouverez ici une cheatsheet du c++, des choses que je pense vous seront utile par la suite.

## Compilation

La compilation est identique qu'en C, mais on utilisera un compilateur c++ (comme g++ par exemple). De plus, on utilisera les extentions .cpp ou .cc, et .hpp ou .hh

.cpp et .cc sont strictement identiques, ce n'est qu'une questions de norme. Votre programme compilera peut importe lequel vous choisissez.

## Librairie Standard

En C, on utilisait le header `<stdlib.h>` et `<stdio.h>`. C'est ce qu'on appelle la librairie standard. Le c++ possède sa propre librairie standard, et on inclura en général le header `<iostream>`. C'est dans ce header que sont définis les fonctions `std::cout` et `std::cin`

Ces fonctions se trouvent dans le `namespace std` : un namespace permet de regrouper des fonctions et des classes ensemble. Cela permet que deux fonctions aient le même nom, mais ne soient pas dans le même namespace.
```cpp
#include <iostream>
std::string a;
// On pourrait imaginer un namespace uvsq contenant une classe string
uvsq::string b;
```
Vous verrez parfois, en début de fichier `using namespace std;`. Cela permet d'écrire `cout` au lieu de `std::cout`. Même si cet fonctionnalité est pratique, je vous recommande de ne pas faire comme sa, et de préciser le `namespace` a chaque fois, ou bien de préciser le `namespace` de manière local :

```cpp
#include <iostream>
int main()
{
   using namespace std;
   cout << "Test << endl;
   ...
}

```

## Pointeur, Reference

Les pointeurs font leur retour en c++, sous la même forme qu'en C.
```cpp
int a = 5;
int* b = &a;
```
Toutes les fonctionnalités liés au pointeur en C existe aussi en c++

Cependant, le c++ offre une nouvelle notions qu'on appelle référence. Les référence sont en réalité des pointeurs, mais ils sont plus simple d'utilisations que ces derniers et offres certaines nouvelles fonctionnalités (Que je présenterai plus tard).
```cpp
int a = 5;
int* b = &a;
int& c = a;

std::cout << "a :" << a << " b :" << *b << " c : " << c << std::endl;
// Vous pouvez voir qu'on peut directement écrire 'c', contrairement a 'b' ou il faut écrire *b pour accéder a la valeur
// Modifier 'c' revient a modifier 'a'
```
Grosse différence cependant, les référence ne peuvent pas être **réassigné**
```cpp
int a = 5, b = 10;
int* ptr = &a;
int& ref = a;

ptr = &b; // Désormais, 'ptr' pointe sur 'b'
ref = b; // strictement équivalent a 'a = b', donc on modifie l'objet référencé mais on ne peut pas déplacer la référence 
```
De plus, une référence ne peut pas être vide
```cpp
int& ref; // Erreur ! Une référence doit être initialisé !
```

Une fonction peut donc prendre des références en paramètres. Modifiez un paramètre revient donc a modifier l'objet fourni a la fonction, de la même manière que modifier un pointeur modifie la valeur en mémoire.

## New, delete, delete[] - Allocations dynamique

En C, on utilisait les fonctions `malloc` et `free` pour réalisé de l'allocation dynamique.
Ces opérateurs existent toujours en C++, mais on préfère utilisé les nouvelles fonctions `new`, `delete`, et `delete[]`. Dans tout les cas, il ne faut pas mélanger ces opérateurs (ne pas `delete` de la mémoire `malloc`)

```cpp
int* tableau = new int[500];
delete[] tableau;
```
En c++, il n'existe pas de fonction `realloc`

## Surcharge de fonction

En c++, il est possible que plusieurs fonctions aient le même nom, a conditions que leur paramètres soient différents. Il est donc possible de faire:
```cpp
void f(int a);
void f(char a);
void f(double a);

int main()
{
  f(5);
  f(5.0);
  f('c');
  // la fonction approprié est appelé
}
```
On appelle ce processus, la `surcharge` de fonctions.

## Classes, objet et structure

Le c++ combine a la fois les `structure` du C, ainsi que la notion de `classe`. En réalité, les deux ont un fonctionnement strictement identique, a une différence prés : Dans une classe, tout les membres sont `private` par défaut. Dans une `structure`, tout les `membre` sont `public` par défaut.

```cpp
class maClasse {
...
};

struct maStruct {
...
}
```
Contrairement au C, on peut directement utiliser `maStruct` au lieu de `struct maStruct`.

Comme en C, on peut ajouter des `attributs` au classe, mais aussi des `méthodes` comme en java

```cpp
class maClasse {
private: 
 int m_a;
 int m_b;
public:
 void f();
};
```

Les `structure` peuvent également avoir des `méthodes`.

## Constructeur et destructeur

Comme en java, une classes possède un `méthodes` spécial nommé `constructeur`. Le `constructeur` est une fonction qui est automatiquement appelé lorsqu'un objet est instancié, peut importe la manière. 

```cpp
class maClasse {
private: 
 int m_a;
 int m_b;
public:
 maClasse(int x, int y)
 {
   m_a = x;
   m_b = y;
 }
 void f() {...};
};
```

Ici, le `constructeur` prend en paramètres deux entier pour initialiser ses `attributs` `x` et `y`.

Contrairement au java, les classes ont aussi ce qu'on appelle un `destructeur`. C'est l'opposé du constructeur, c'est une méthode qui est automatiquement appelé lorsque l'objet va être supprimé de la mémoire, que sa soit par `delete` ou tout simplement une sortie de bloc.

```cpp
class maClasse {
public:
 ~maClasse() {...};
};
```
Le destructeur est nécessairement public (sauf si la classe n'est jamais instancier) est possède la signature `~nomDeClasse()`. On se sert du destructeur pour désallouer la mémoire, ou fermez des fichiers ouvert par exemple. Attention, si le programme crash, il n'est pas certain que les objets soient détruits.

**Notion importante : votre compilateur va automatiquement créer un constructeur et un destructeur si vous ne le faite pas.**

Cependant, vous pouvez faire en sorte que cela n'arrive pas
```cpp
class maClasse {
public:
 maClasse() = delete;
};
```

Ici, vous indiquez au compilateur qu'il ne doit pas créer de constructeur

En tout, votre compilateur est **capable** de créer les 6 fonctions suivante
```cpp
maClasse();
~maClasse();

maClasse(maClasse const& val);
maClasse(maClasse&& val);

operator=(maClasse const& val);
operator=(maClasse&& val);
```
Cela ne veut pas dire qu'il pourra le faire dans tous les cas, ni qu'il le fera. 

On reverra certaines de ces fonctions plus tard.

## Surcharge d'opérateurs

De la même manière qu'on peut surcharger une fonction, on peut surcharger des `méthodes`, notamment les `constructeurs` :
```cpp
class maClasse {
public:
  maClasse();
  maClasse(int a);
  maClasse(int a, int b);
}
```

On parle de **surcharge d'opérateur**, lorsqu'on surcharge les opérateurs basique comme `+, -, >, <=, [], (), +=,...`

Cela permet d'additionner deux objets de la même manière qu'on pourrait additionner deux entiers
```cpp
int a = 5, b = 5;
a = a + b;

maClasse c, d;
c = c + d; // Ici, on utilise la surcharge de l'opérateur +
```

Voici comment implémenter de telle fonctions :
```cpp
class maClasse {
private:
  int m_a;
public:
  // Ici, on surcharge les constructeurs
  maClasse() : m_a(0) {}; // On utilise ici une liste d'initialisation
  maClasse(int a) : m_a(a) {};
 
  // On surcharge l'opérateur +
  maClasse operator+(maClasse val)
  {
    return maClasse(val.m_a + m_a);
  }
}
```
Je n'ai pas encore parlé des liste d'initialisation : il s'agit de suivre le constructeur d'une liste qui va initialiser ses membres. 

Elle prend la forme : `maClasse() : a(0), b(0) {...};`. 

Il est recommandé d'utiliser une telle forme le plus souvent possible, c'est plus optimisé que d'initialiser les membres dans le corps du constructeur.

Je ne vais pas détailler comment surcharger chaque opérateur, je vous invite a trouvez des exemples sur internet. Par exemple, si vous avez un doute sur comment surchargez operator<<, vous pouvez rechercher "_**c++ operator<< overloading**_".

