

De la même manière qu'on peut surcharger une fonction, on peut surcharger des `méthodes`, notamment les `constructeurs` :
```cpp
class maClasse {
public:
  maClasse();
  maClasse(int a);
  maClasse(int a, int b);
}
```

On parle de **surcharge d'opérateur**, lorsqu'on surcharge les opérateurs basiques comme `+, -, >, <=, [], (), +=,...`

Cela permet d'additionner deux objets de la même manière qu'on pourrait additionner deux entiers :
```cpp
int a = 5, b = 5;
a = a + b;

maClasse c, d;
c = c + d; // Ici, on utilise la surcharge de l'opérateur + et de l'opérateur =
c += d; // Ici, on utilise la surcharge de l'opérateur +=
```

Voici comment implémenter de telles fonctions :
```cpp
class maClasse {
private:
  int m_a;
public:
  maClasse(int a) : m_a(a) {};
 
  maClasse operator+(maClasse const& val)
  {
    return maClasse(val.m_a + m_a);
  }
}
```
> [Exemple complet](https://github.com/Thukisdo/Langages-avancees/wiki/Exemple-de-surcharge-d'op%C3%A9rateur-simple)

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Pointeurs-intelligents)