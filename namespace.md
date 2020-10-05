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

Comme dit précédemment, il est considéré comme mauvais d'utiliser :
```
using namespace std;
```
En effet, même si c'est très pratique d'écrire `string` plutôt que, `std::string`, cela revient a complètement ignoré le découpage des namespace.
De plus, si vous l'écrivez a l'intérieur d'un `.hpp`, tout les fichier qui inclueront votre `fichier.hpp` contiendront la ligne `using namespace std`, ce qui risque donc de posez problème aux utilisateurs de votre code.


[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Pointeur,-r%C3%A9f%C3%A9rence)