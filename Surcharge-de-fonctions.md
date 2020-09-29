# Surcharge de fonction

En c++, il est possible que plusieurs fonctions aient le même nom, a conditions que leur paramètres soient différents. Il est donc possible de faire:
```cpp
void f(int a);
void f(char a);
void f(double a);

int main()
{
  f(5);
  f(5.0);
  f('c');
  // la fonction approprié est appelé
}
```
On appelle ce processus, la `surcharge` de fonctions.

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Classes,-objet-et-structure)