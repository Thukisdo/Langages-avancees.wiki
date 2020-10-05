# New, delete, delete[]
En C, on utilisait les fonctions `malloc` et `free` pour réaliser de l'allocation dynamique.
Ces fonctions existent toujours en C++, mais on préfère utiliser les nouveaux mots clés `new`, `delete`, et `delete[]`. Dans tous les cas, il ne faut pas mélanger ces opérateurs (ne pas `delete` de la mémoire `malloc`)

De plus, contrairement au C, il n'est pas nécessaire d'utilise sizeof  ou bien de devoir calculer la taille de l'objet, `new` le fait tout seul :

```cpp
int* monEntier = new int;
*monEntier = 5;
std::cout << *monEntier; // 5
delete monEntier;
```

Pour allouer un tableau, la syntaxe change un peu :
```cpp
int tableauStatique[500]; // Comme en C !
int* tableauDynamique = new int[500]; // On précise directement la taille du tableau dans le new
delete[] tableauDynamique; // on doit utiliser delete[] pour un tableau !
```
En c++, il n'existe pas de fonction `realloc` : pour agrandir un tableau, on doit directement le remplacer par un tableau plus grand.

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Surcharge-de-fonctions)