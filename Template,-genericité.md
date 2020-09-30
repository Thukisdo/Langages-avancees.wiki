
Le c++ intègre des notions de `généricité`. On appelle cela, des `Template`

```cpp
template<typename T>
void f(T a)
{
  std::cout << a;
}

f(5);
f("Je suis une std::string");
f('c');
```

Vous voyez que au lieu d'écrire 3 fonctions différentes, on a écrit une `fonction générique` qui accepte tout les types.

Cependant il faut que le type soit compatible avec la fonction : 
```cpp
template<typename T, typename X>
void f(T a, X b)
{
  a + b;
}
f(5, "a"); // Erreur ! Aucun `template` valide trouvé : pas d'opérateur '+' entre les types <int> et <std::string>
```

Le compilateur va effectuer de la `déduction de type`. Cette notion sera très importante plus tard.

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Exception-et-gestion-d'erreurs)