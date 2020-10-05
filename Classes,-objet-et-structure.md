# Classe et structure
Le c++ combine à la fois les `structures` du C, ainsi que la notion de `classe`. En réalité, les deux ont un fonctionnement strictement identique, à une différence près : Dans une classe, tous les `membres` sont `private` par défaut. Dans une `structure`, tout les `membres` sont `public` par défaut.

```cpp
class maClasse {
...
};

struct maStruct {
...
};
```
Contrairement au C, on peut directement utiliser `maStruct` au lieu de `struct maStruct`. Pour la suite du cours, je ne parlerais que de `class`, mais cela s'applique aussi au `struct`

# Membres de classe

## Attributs

Comme en C, on peut ajouter des `attributs` au classe :

```cpp
// maClasse.hpp
class maClasse {
private: 
   int m_a;

protected:
   int m_b;

public:
   int m_c;
};
```

Ici, `private`,`public` et `protected` permettent de définir la `visibilité` des attributs de la classe.

* `private` : l'attribut est accessible uniquement a l'intérieur de la classe
* `protected` : l'attribut est accessible dans la classe, mais aussi dans les classes filles
* `public` : l'attribut est accessible partout

## Méthode

On peut également ajouter des fonctions dans les classes. Ces fonctions portent le doux nom de `méthodes`.

```cpp
// maClasse.hpp
class maClasse {
private: 
   void ajouter(int const& a);

public :
   void afficher() const; // Méthode constante
};
```

Vous pouvez voir qu'on doit aussi définir la `visibilité` des `méthodes`.

# .cpp et .hpp

Il est souvent nécessaire de séparer la déclaration de l'implémentation d'une classe. On fait alors comme en C, un `fichier.hpp` et `fichier.cpp` (ou bien `.cc` et `.hh`, je ne suis pas là pour vous juger)

```cpp
// maClasse.hpp
class maClasse {
private: 
   int m_a;

public:
   void afficher() const; // Méthode constante
};
```

```cpp
// maClasse.cpp
maClasse::afficher() // il est nécessaire de préciser de quelle classe on parle
{
  ...
}
```

# _**Pour résumer**_

* Les `classes` et les `structures` ont le même fonctionnement. 
* Une instance d'une `classe` est nommé `objet`
* Une `classe` (ou une `structure`) peut avoir des variable nommés `attributs`
* Une `classe` (ou une `structure`) peut avoir des fonctions nommés `méthodes`
* Il est important de définir la `visibilité` des membres avec `private`, `protected` ou `public`
* Par défaut dans une classe tout est `private`, dans une structure tout est `public`.

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Constructeur-et-destructeur)