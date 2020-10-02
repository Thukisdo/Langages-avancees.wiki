
En dehors des classes, le mot clé `static` a la même signification qu'en C.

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