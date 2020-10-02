
Le c++ combine à la fois les `structures` du C, ainsi que la notion de `classe`. En réalité, les deux ont un fonctionnement strictement identique, à une différence près : Dans une classe, tous les `membres` sont `private` par défaut. Dans une `structure`, tout les `membres` sont `public` par défaut.

```cpp
class maClasse {
...
};

struct maStruct {
...
};
```
Contrairement au C, on peut directement utiliser `maStruct` au lieu de `struct maStruct`.

Comme en C, on peut ajouter des `attributs` au classe, mais aussi des `méthodes` comme en java :

```cpp
class maClasse {
private: 
 int m_a;
 int m_b;
public:
 void f();
};
```

Les `structures` peuvent également avoir des `méthodes`.

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Constructeur-et-destructeur)