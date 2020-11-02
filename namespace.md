# Namespace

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

## Utilité

Les `namespace` permettent d'éviter les conflits entre deux éléments qui portent le même nom. Les `namespace` rajoutent donc une surcouche aux identifiants.

Une autre utilité est de pouvoir découper un programme en fonctionnalités : on pourrait regrouper toutes les fonctions d'erreur dans le `namespace error`, les fonctions d'affichage dans le `namespace affichage` etc...


***
## Namespace std
Comme dit précédemment, il est considéré comme mauvais d'utiliser :
```
using namespace std;
```
L'objectif même des `namespace` est de pouvoir découper le code. En utilisant `using namespace std`, vous ignorez complètement ces découpages, et donc rendez obsolète l'utilisation des `namespace`. De plus, de nombreuses librairies utilisent des classes ou des fonctions qui portent le même nom :
```cpp
#include <vector>
#include <SFML/graphics.hpp> // librairie graphique
using namespace std;
using namespace sf;

Vector2f a; // Est-ce un sf::Vector2f ? un sf::Vector<> ? un std::vector<> ?
String a; // std::string ? sf::String ?
```

Je vous conseille de complètement oublier l'existence de `using namespace std` et de toujours préciser le nom complet.


***


# _**Pour résumer :**_

- Les `namespace` permettent au compilateur de résoudre les conflits de nom.
- Les `namespace` permettent de regrouper du code en fonctionnalité.
- Il est peu recommandé d'utiliser `using namespace std`

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Pointeur,-r%C3%A9f%C3%A9rence)