# Librairie Standard
En C, on utilisait le header `<stdlib.h>` et `<stdio.h>`. C'est ce qu'on appelle la l`ibrairie standard`. Le c++ possède sa propre `librairie standard`, et on inclura en général le header `<iostream>`. 

## cout et cin

La sortie standard se gere a l'aide des objets std::cout et std::cin. Les fonctions de type printf existent toujours, mais il vaut mieux utiliser les fonctions plus modernes offerte par le c++.

```cpp
#include <iostream>
int main() {

    printf("Je suis un cheval !\n");
    // devient
    std::cout << "Je suis un cheval\n";

    int a;

    scanf("%i", &a);
    // devient
    std::cin >> a;
}
```

Nous verrons en détails ce qu'est `std::<truc>` dans le prochain cours.

La librairie standard est très large, est contient par exemple des tableaux dynamique, des listes, des piles, des strings, et bien d'autre. Il m'est impossible de donnez une liste exhaustive, alors je vous invite a vous renseignez sur internet si vous cherchez un élément spécifique.


[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/namespace)