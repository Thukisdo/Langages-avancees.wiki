Comme en C, le c++ possède des mots clés permettant de modifier le comportement du programme.

On retrouve les mots clés `const` ainsi que `static`.

`const` peut avoir trois significations :


## Variable constante


- Il peut indiquer qu'une variable est `constante` et ne peut pas être modifiée après avoir été assignée :

```cpp
int a = 5;
int const b = 10;
const int d; // Erreur ! Une variable constante doit être initialisée

a = b;
b = a; // Erreur ! b est constante
```

`const` peut être positionné avant ou après le `type`, dans les deux cas cela signifie la même chose. 

Cependant, cela change avec les `pointeurs` :
```cpp
int a = 5;
int const b = 10;
const int c = 10; // Identique

const int& ref = a;
int const& ref2 = a; // Identique

int const * ptr = &b; // Pointeur sur une variable constante, ptr peut être modifié mais pas *ptr
int * const ptr2 = &b; // Pointeur constant sur une variable, ptr2 ne peut pas être modifié mais *ptr2 oui
```


## Argument constant

- Il peut indiquer qu'une fonction ne pourra pas modifier ses paramètres :

```cpp
int f(int const& val)
{
  val = 10; // Erreur ! Impossible de modifier une variable déclarée `const`
}

int a = 5;
f(a); // On voit ici que notre variable est automatiquement convertie vers `const int`
```

## Objet et méthode constante


Nous verrons la notion d'objet plus tard, mais je vous le dis maintenant
- Il peut indiquer qu'une méthode ne modifie pas son objet :

```cpp
maClasse {
private:
 int a;
public:
  const int ajouter(int val) 
  { 
    a += val;
    return a;
  }
  void afficher() {std::cout << a;}
  void afficherConst() const // <--------- Juste ici !
  {
    std::cout << a;
  }
}

const maClasse test;

test.ajouter(); // Erreur ! test est déclaré `const` mais ajouter n'est pas `const`
test.afficher(); // Erreur ! test est déclaré `const` mais afficher n'est pas `const`
test.afficherConst(); // Pas d'erreur
```

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Static)