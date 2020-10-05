Un `namespace` désigne un espace de nom. Autrement dit, c'est un regroupement de symboles, que cela soit des classes, des fonctions, etc...

Pour déclarer un `namespace` :

```cpp
namespace uvsq {

 int f();

}
```
```cpp
int main()
{
 uvsq::f();
 ...
}
```
Un `namespace` peut être découpé en plusieurs fichiers :
```cpp
//---utils.hpp
namespace utils {...}
```
```cpp
//---logger.hpp
namespace utils{...}
```
```cpp
//---main.cpp
#include "utils.hpp"
#include "logger.hpp"

// ici, le namespace utils est la fusion des namespace de chaque fichier
```

Il est possible de déclarer des `namespace` dans des `namespace`. C'est le cas de \<chrono\>
```cpp
std::chrono::high_resolution_clock::now();
```
Ici, le namespace chrono se trouve dans le namespace std.

***

Comme dit précédemment, il est considéré comme mauvais d'utiliser :
```
using namespace std;
```
L'objectif même des namespace est de pouvoir découper le code. En utilisant `using namespace std`, vous ignorez complétement ces découpages, et donc rendez obsolète l'utilisation des namespace. De plus, de nombreuses librairies utilise des classes ou des fonctions qui portent le même nom :
```cpp
#include <vector>
#include <SFML/graphics.hpp> // librairie graphique
using namespace std;
using namespace sf;

Vector2f a; // Est-ce un sf::Vector2f ? un sf::Vector<> ? un std::vector<> ?
String a; // std::string ? sf::String ?
```

Je vous conseille de complétement oublier l'existence de `using namespace std` et de toujours préciser le nom complet.

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Pointeur,-r%C3%A9f%C3%A9rence)