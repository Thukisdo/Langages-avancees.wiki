# Map & Set

Il existe deux types de conteneur supplémentaires fréquemment utilisés.

## Map
Les maps correspondent à des Dictionnaires. Ils permettent de créer des associations `clé/valeur`.
```cpp
#include <map>


std::map<std::string, double> note_eleves;

note_eleves.emplace("Thuki", 20);
note_eleves.emplace("Truc", 20);
note_eleves.emplace("Machin", 20);

std::cout << note_eleves.find("Thuki");

if (note_eleves.count("Mathys"))
    std::cout << notes_eleves["Mathys"];

for (auto& i : note_eleves)
    std::cout << i;
```
Ici, on insère des `paires` `clé/valeur` : Chaque note est associée avec un `std::string` représentant un prénom

Il est possible de créer des dictionnaires avec des clés custom. Pour cela, il faut d'abord dériver le template
`std::hash<maClasse>`, puis implémenter l'opérateur d'égalité pour la classe `maClasse::operator==()`

Après cela, il sera possible de faire
```cpp
std::map<maClasse, double> map;
```

Vous trouverez la Doc' complete [ici](http://www.cplusplus.com/reference/map/map/find/)

## Set

Un set est une structure un peu particulière : en effet, il ne stocke pas de clé mais uniquement des valeurs. De plus, ces
valeurs doivent être uniques.

```cpp
#include <set>

std::set<int> set_nombre;

set_nombre.insert(10);
set_nombre.insert(10);
set_nombre.insert(10);
set_nombre.insert(20);
set_nombre.insert(20);
set_nombre.insert(20);
set_nombre.insert(30);
set_nombre.insert(30);
set_nombre.insert(30);

for (auto&i : set_nombre)
    std::cout << i;
```
```
10
20
30
```

Comme vous pouvez voir, il n'y a aucun duplicata.
