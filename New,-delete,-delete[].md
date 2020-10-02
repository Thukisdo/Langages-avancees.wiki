
En C, on utilisait les fonctions `malloc` et `free` pour réaliser de l'allocation dynamique.
Ces fonctions existent toujours en C++, mais on préfère utiliser les nouveaux mots clés `new`, `delete`, et `delete[]`. Dans tous les cas, il ne faut pas mélanger ces opérateurs (ne pas `delete` de la mémoire `malloc`)

```cpp
int* tableau = new int[500];
delete[] tableau;
```
En c++, il n'existe pas de fonction `realloc`

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Surcharge-de-fonctions)