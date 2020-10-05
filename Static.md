# Static

## Rappel de C
En dehors des classes, le mot clé `static` a la même signification qu'en C.

Il sert a indiquer qu'une variable a la même durée de vie que le programme : elle sera allouer au début de programme, et supprimer a la fin

```cpp
int const& f(int a)
{
   static int res = 0; // La variable est déclarer une fois, et restera la même pendant tout le programme
   res += a;
   return res;
}

std::cout << f(5); // 5
std::cout << f(3); // 8
std::cout << f(2); // 10
```

## Static dans une classe

Dans une classe, il fonctionne comme en java, il indique qu'un `membre` de la `classe` appartient a la `classe` en soit, et non pas à un `objet` en particulier :

```cpp
maClasse {
private:
  static int nombre_de_classe;

public:
  static const int getNbrClasse();
};

maClasse::nombre_de_classe = 0;
maClasse::getNbrClasse() 
{
  return nombre_de_classe;
}
```
Ici, la variable `nombre_de_classe` est commune pour tous les objets, de même pour la méthode `getNbrClasse()`

```cpp
maClasse a;

std::cout << maClasse::getNbrClasse(); // valide
std::cout << a.getNbrClasse(); // valide, affiche le meme resultat qu'au dessus
```

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/auto)