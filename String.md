# String

Comme en java, la librairie standard du c++ propose une classe String, nommé `std::string`

Cependant, `std::string` n'est pas un type de base comme int ou double, contrairement au java. `std::string` est une classe.

## Création

Pour créer un string, rien de plus simple :

```cpp
#include <string> // Pas nécessaire, mais rajoute beaucoup de fonctionnalités !

std::string nom("Thuki");
std::string prenom = "sdo";
std::string lettre('c');
```

Il ne faut pas confondre \<string> et <string.h>
* \<string> est la librairie c++ qui contient les `std::string` et autres
* <string.h> est la librairie C qui contient `strlen`, `strcat`, etc.

Il est aussi possible de créer un string depuis un autre :

```cpp
std::string nom("Thuki");
std::string test = nom; // test = "Thuki"
```

Ou bien de créer un string vide :

```cpp
std::string vide = "";
```

## Utilisations

La classe `std::string` possède de très nombreuses méthodes, je ne pourrais donc pas toutes les détailler ici, je vais
donc me contenter des méthodes les plus utilisé.

### Taille

* `std::string::size()` ou `::length()` retourne la taille du string
* `std::string::clear()` vide le tableau interne et le désalloue
* `std::string::empty()` retourne vrai si la string est vide

### Getter

* `std::string::c_str()` renvoi un `const char*` sur le tableau interne de la string
* Il est aussi possible d'utiliser `[]` comme sur un tableau
    ```cpp
    std::string test = "Thuki"
    test[0];
    ```
    Cependant, il n'est pas possible de modifier la string ainsi !
    ```cpp
    std::string test = "Thuki"
    test[0] = 't'; // Erreur ! test[0] est const
    ```

### Modifications

Il est possible de d'additionner des strings ou des char ensemble directement
```cpp
std::string nom = "Thuki", prenom = "sdo";
std::string nom_prenom = nom + prenom;
```

Mais aussi de supprimer des lettres ou d'en ajouter !
```cpp
std::string nom = "ThiEEEsdo";
nom.erase(3, 3);
nom.insert(3, "uk");
std::cout << nom; // Thukisdo
```

### Comparaisons

Il est tout à fait possible de comparer deux strings ensemble :

```cpp
std::string nom = "Thukisdo";
std::string prenom = "Thukisdo";
if (nom == prenom)
    std::cout << "Egale !\n"
else if (nom != prenom)
    std::cout << "Pas egale !\n"

if (nom > prenom)
    ...
```
À noter : les operateurs >, <, >=, <= compare chaque lettre une a une, et utilise les valeurs ascii.


Je vais m'arreter la car je viens de présenter les méthodes les plus souvent utilisées, mais je vous
invite à consulter [ce lien](http://www.cplusplus.com/reference/string/string/) pour voir la doc'
complete de `std::string` !
