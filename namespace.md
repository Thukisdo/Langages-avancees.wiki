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

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Pointeur,-r%C3%A9f%C3%A9rence)