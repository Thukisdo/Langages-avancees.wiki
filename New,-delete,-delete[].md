## New, delete, delete[] - Allocations dynamique

En C, on utilisait les fonctions `malloc` et `free` pour réaliser de l'allocation dynamique.
Ces opérateurs existent toujours en C++, mais on préfère utiliser les nouvelles fonctions `new`, `delete`, et `delete[]`. Dans tout les cas, il ne faut pas mélanger ces opérateurs (ne pas `delete` de la mémoire `malloc`)

```cpp
int* tableau = new int[500];
delete[] tableau;
```
En c++, il n'existe pas de fonction `realloc`

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Surcharge-de-fonctions)