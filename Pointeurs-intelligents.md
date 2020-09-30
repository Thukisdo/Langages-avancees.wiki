
En c++, il est considéré comme mauvais d'utiliser des `pointeurs nu` (`naked pointers`). On désigne par ce terme les `pointeurs` comme on les utilise en C.

A la place, on préfère utiliser ce qu'on appelle des `pointeurs intelligent`.

```cpp
#include <memory>

std::shared_ptr<int> monPointeur;
std::unique_ptr<int> monPointeur;
```

Les `pointeurs` sont contenus a l'intérieur d'une classe nommé `pointeurs intelligent`  (`smart pointers`). Ces classes sont responsable de la gestion de la mémoire. Autrement dit, elle s'occuperont de faire le `delete` ou `delete[]` a votre place le moment venu, lorsque leur `destructeur` sera appelé. 

## Utilisation

Tout les pointeurs intelligent ont un fonctionnement en commun. Leur fonctionnement spécifique est détaillé plus bas.

Ces pointeurs s'utilise comme en C.

```cpp
std::unique_ptr<int[]> monPointeur(new int[50]);

monPointeur[20] = 10;

int a = monPointeur[0];
// pas besoin de faire de `delete`, le pointeur le fera tout seul
```

Il est possible d'obtenir le pointeur nu 
```cpp
std::unique_ptr<int[]> monPointeur = std::make_unique<int[]>(50);

int* tabl = monPointeur.get();
// Attention ! ici monPointeur sera détruit automatiquement, tabl sera donc invalide !
```

On en distingue deux type principaux : 

***

## Le pointeur partagé

```cpp
#include <memory>

std::shared_ptr<int> monPointeur;
```

partagé signifie ici que plusieurs pointeurs peuvent pointer vers la même adresse. Le shared_ptr va stocker le nombre d'instance de shared_ptr qui pointe vers sa mémoire. Lorsque se nombre atteint 0, la mémoire est désalloué.

```cpp
std::shared_ptr<int> monPointeur = std::make_shared<int>();
std::shared_ptr<int> a, b, c, d;

a = b = c = d = monPointeur; // Tout les pointeurs pointe vers la même mémoire
// ici, tout les pointeurs seront détruit, plus personne ne pointe donc vers la mémoire
// elle est donc désalloué automatiquement
```

**Attention : il est compliqué de créer un tableau dans un shared_ptr** et vous risqué de rencontrez des problèmes de destructeur. Cela devrait être possible dans c++20.

## Pointeur unique

```cpp
#include <memory>

std::unique_ptr<int> monPointeur;
```

`unique` signifie que la mémoire n'appartient qu'a un seul pointeur

```cpp
#include <memory>

std::unique_ptr<int> monPointeur = std::make_unique<int>();
std::unique_ptr<int> a, b, c, d;

a = b = c = d = monPointeur; // Erreur ! impossible de partager la mémoire 

a = std::move(monPointeur); // on réattribue la mémoire de `monPointeur` vers `a`
```