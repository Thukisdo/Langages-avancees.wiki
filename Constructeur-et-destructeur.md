
## Constructeur et destructeur

Comme en java, une classes possède une `méthode` spécial nommé `constructeur`. Le `constructeur` est une fonction qui est automatiquement appelé lorsqu'un objet est instancié, peut importe la manière. 

```cpp
class maClasse {
private: 
 int m_a;
 int m_b;
public:
 maClasse(int x, int y)
 {
   m_a = x;
   m_b = y;
 }
 void f() {...};
};
```

Ici, le `constructeur` prend en paramètres deux entier pour initialiser ses `attributs` `x` et `y`.

Contrairement au java, les classes ont aussi ce qu'on appelle un `destructeur`. C'est l'opposé du constructeur, c'est une méthode qui est automatiquement appelé lorsque l'objet va être supprimé de la mémoire, que ça soit par `delete` ou tout simplement une sortie de bloc.

```cpp
class maClasse {
public:
 ~maClasse() {...};
};
```
Le destructeur est nécessairement public (sauf si la classe n'est jamais instancier) est possède la signature `~nomDeClasse()`. On se sert du destructeur pour désallouer la mémoire, ou fermez des fichiers ouvert par exemple. 

**Attention, si le programme crash, il n'est pas certain que les objets soient détruits.**

Je n'ai pas encore parlé des liste d'initialisation : il s'agit de suivre le constructeur d'une liste qui va initialiser ses membres. 

Elle prend la forme : 
```cpp
class maClasse {
private:
 int m_x, m_y;
public:
 maClasse() : x(0), y(0) {...};
};
```

Il est recommandé d'utiliser une telle forme le plus souvent possible, c'est plus optimisé que d'initialiser les membres dans le corps du constructeur.

**Notion importante : votre compilateur va automatiquement créer un constructeur et un destructeur si vous ne le faite pas.**

Cependant, vous pouvez faire en sorte que cela n'arrive pas
```cpp
class maClasse {
public:
 maClasse() = delete;
};
```

Ici, vous indiquez au compilateur qu'il ne doit pas créer de constructeur

En tout, votre compilateur est **capable** de créer les 6 fonctions suivante
```cpp
maClasse();
~maClasse();

maClasse(maClasse const& val);
maClasse(maClasse&& val);

operator=(maClasse const& val);
operator=(maClasse&& val);
```
Cela ne veut pas dire qu'il pourra le faire dans tous les cas, ni qu'il le fera. 

On reverra certaines de ces fonctions plus tard.


**[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Template,-genericit%C3%A9)**
