
## Pointeur, Reference

Les pointeurs font leur retour en c++, sous la même forme qu'en C.
```cpp
int a = 5;
int* b = &a;
```
Toutes les fonctionnalités liés au pointeur en C existe aussi en c++

Cependant, le c++ offre une nouvelle notion qu'on appelle référence. Les référence sont en réalité des pointeurs, mais ils sont plus simple d'utilisations que ces derniers et offres certaines nouvelles fonctionnalités (Que je présenterai plus tard).
```cpp
int a = 5;
int* b = &a;
int& c = a;

std::cout << "a :" << a << " b :" << *b << " c : " << c << std::endl;
// Vous pouvez voir qu'on peut directement écrire 'c'
// contrairement a 'b' ou il faut écrire *b pour accéder a la valeur
// Modifier 'c' revient a modifier 'a'
```
Grosse différence cependant, les référence ne peuvent pas être **réassigné**
```cpp
int a = 5, b = 10;
int* ptr = &a;
int& ref = a;

ptr = &b;// Désormais, 'ptr' pointe sur 'b'
ref = b; // strictement équivalent a 'a = b'
         // donc on modifie l'objet référencé mais on ne peut pas déplacer la référence 
```
De plus, une référence ne peut pas être vide
```cpp
int& ref; // Erreur ! Une référence doit être initialisé !
```

Une fonction peut donc prendre des références en paramètres. Modifiez un paramètre revient donc a modifier l'objet fourni a la fonction, de la même manière que modifier un pointeur modifie la valeur en mémoire.

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/New,-delete,-delete%5B%5D)