## Librairie Standard

En C, on utilisait le header `<stdlib.h>` et `<stdio.h>`. C'est ce qu'on appelle la librairie standard. Le c++ possède sa propre librairie standard, et on inclura en général le header `<iostream>`. C'est dans ce header que sont définis `std::cout` et `std::cin`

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

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/namespace)