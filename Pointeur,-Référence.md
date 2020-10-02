

Les pointeurs font leur retour en c++, sous la même forme qu'en C.
```cpp
int a = 5;
int* b = &a;
```
Toutes les fonctionnalités liées au pointeur en C existe aussi en c++

Cependant, le c++ offre une nouvelle notion qu'on appelle référence. Les références sont en réalité des pointeurs, mais ils sont plus simples d'utilisation que ces derniers et offrent certaines nouvelles fonctionnalités (Que je présenterai plus tard).
```cpp
int a = 5;
int* b = &a;
int& c = a;

std::cout << a << *b << c << std::endl;
// Vous pouvez voir qu'on peut directement écrire 'c'
// contrairement a 'b' ou il faut écrire *b pour accéder a la valeur
// Modifier 'c' revient a modifier 'a'
```
Grosse différence cependant, les références ne peuvent pas être **réassignées**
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

De la même manière qu'une fonction peut recevoir un pointeur, elle peut recevoir des références.

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/New,-delete,-delete%5B%5D)