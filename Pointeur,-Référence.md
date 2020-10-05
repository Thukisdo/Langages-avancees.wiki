
# Pointeur
Les pointeurs font leur retour en c++, sous la même forme qu'en C.
```cpp
int a = 5;
int* b = &a;
```
Toutes les fonctionnalités liées au pointeur en C existe aussi en c++.
Seule différence, on parle ici de pointeur nu ou `naked pointer`, en opposition au `smart pointer` que l'on verra dans la partie avancé de ce cours.

Je ne vais pas m'attarder sur leur fonctionnement, car il est strictement identique a celle du C.


# Référence
De plus, le c++ offre une nouvelle notion qu'on appelle référence. Les références sont en réalité des pointeurs, mais ils sont plus simples d'utilisation que ces derniers et offrent certaines nouvelles fonctionnalités (que je présenterai plus tard).
```cpp
int a = 5;
int* b = &a;
int& c = a; // référence de type int

std::cout << a << *b << c << std::endl;
// Vous pouvez voir qu'on peut directement écrire 'c'
// contrairement a 'b' ou il faut écrire *b pour accéder a la valeur
```

Modifier `c` revient a modifier `a`. On dit que `c` est un alias de `a` : les deux désigne la même variable en mémoire


Grosse différence cependant, les références **ne peuvent pas être réassignées**
```cpp
int a = 5, b = 10;
int* ptr = &a;
int& ref = a;

ptr = &b;// Désormais, 'ptr' pointe sur 'b'
ref = b; // strictement équivalent à 'a = b'
         // donc on modifie l'objet référencé mais on ne peut pas déplacer la référence 
```
De plus, une référence ne peut pas être vide
```cpp
int& ref; // Erreur ! Une référence doit être initialisée !
```


## Référence et Fonction
De la même manière qu'une fonction peut recevoir un pointeur, elle peut recevoir des références et en renvoyer.

```cpp

int& swap(int& a, int& b) // Ici on return int& uniquement pour l'exemple
{
  int c = a;
  a = b;
  b = c;
  return c; // Erreur ! return une reference vers une variable local, qui sera supprimé après la fonction !
  return a; // Pas de soucis !
}

int main()
{
   int a = 5, b = 10;
   std::cout << a << " : " << b; // 5 : 10
   swap(a, b);
   std::cout << a << " : " << b; // 10 : 5
}
```

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/New,-delete,-delete%5B%5D)