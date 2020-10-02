
En c++, il est possible que plusieurs fonctions aient le même nom, à condition que leurs paramètres soient différents. Il est donc possible de faire:
```cpp
void f(int a);
void f(char a);
void f(double a);

int main()
{
  f(5);
  f(5.0);
  f('c');
  // la fonction appropriée est appelée
}
```
On appelle ce processus la `surcharge` de fonctions.

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Const)