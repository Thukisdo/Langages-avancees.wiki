
## Surcharge d'opérateurs

De la même manière qu'on peut surcharger une fonction, on peut surcharger des `méthodes`, notamment les `constructeurs` :
```cpp
class maClasse {
public:
  maClasse();
  maClasse(int a);
  maClasse(int a, int b);
}
```

On parle de **surcharge d'opérateur**, lorsqu'on surcharge les opérateurs basique comme `+, -, >, <=, [], (), +=,...`

Cela permet d'additionner deux objets de la même manière qu'on pourrait additionner deux entiers
```cpp
int a = 5, b = 5;
a = a + b;

maClasse c, d;
c = c + d; // Ici, on utilise la surcharge de l'opérateur +
```

Voici comment implémenter de telle fonctions :
```cpp
class maClasse {
private:
  int m_a;
public:
  // Ici, on surcharge les constructeurs
  maClasse() : m_a(0) {}; // On utilise ici une liste d'initialisation
  maClasse(int a) : m_a(a) {};
 
  // On surcharge l'opérateur +
  maClasse operator+(maClasse val)
  {
    return maClasse(val.m_a + m_a);
  }
}
```
Je n'ai pas encore parlé des liste d'initialisation : il s'agit de suivre le constructeur d'une liste qui va initialiser ses membres. Elle prend la forme : `maClasse(int valeur, char c) : monEntier(valeur), monChar(c) {...};`. Il est recommandé d'utiliser une telle forme le plus souvent possible, c'est plus optimisé que d'initialiser les membres dans le corps du constructeur.


