# Iterateurs
## Introduction
Un `iterateur` est un objet qui désigne **un** element parmi un ensemble.

Essayons de comprendre avec un pointeur :
```cpp
int* array = new int[500];
int* iterateur = array[0];
```
Ici, l'ensemble correspond au tableau array. L'element designé correspond a l'element array[0].

On peut `itérer sur` (parcourir) l'ensemble a l'aide de l'iterateur :

```cpp
for (int i = 0; i < 500; i++)
{
    iterateur++;
    std::cout << *iterateur;
}
```

Vous voyez qu'on peut avancer d'un element en incrémentant le pointeur.

Les pointeurs permettent de bien comprendre l'idée derriere un itérateur. En réalité, les pointeurs sont des itérateurs
"primitifs", on les encapsule dans des classes en c++ !


## Les iterateurs

Les itérateurs de la librairie standard sont bien plus pratique :

```cpp
std::vector<int> array;
for (int i = 0; i < 100; i++) array.push_back(i);

std::vector<int>::iterator it = array.begin(); // un iterateur sur un vector<int>

while (it != array.end())
{
    std::cout << *it;
    i++;
}
```
À premiere vu, cela ressemble beaucoup a un pointeur !
`array.begin()` renvoi un itérateur vers le premier élément d'array. `array.end()` est un peu particulier :
il ne retourne pas le dernier element, mais la fin du tableau. Autrement dit, il désigne l'element juste après la fin.

Il existe un itérateur spécial pour chaque type de conteneur !

Je vous recommande d'utiliser `auto` plutôt que de retenir chaque nom

```cpp
auto it = array.begin();
```
*
   ```
        Par convention, les itérateurs s'apellent souvent "it", de la meme maniere
   qu'une boucle for utilise une variable "i" ou "j".
   ```
## Utilisation générale

Il existe une écriture simplifier pour les itérateurs :
```cpp
for (auto i : array)
    std::cout << i;
```
Qui se lis `pour tous les i dans array` ou `pour i dans array`. Vous voyez qu'on n'a meme plus besoin de manipuler des itérateurs !
Le compilateur le fera a notre place :
```cpp
for (auto it = array.begin(); it != array.end(); it++)
{
    int i = *it;
    std::cout << i;
}
// equivalent a
for (auto i : array)
    std::cout << i;
```
Attention, ici `i` est une copie !

```cpp
for (auto i : array)
    i *= 2; // le tableau ne sera pas modifié ! i est une copie !
```

On peut cependant rajouter une reference dans notre soupe d'iterateur :

```cpp
for (auto& i : array)
    i *= 2; // le tableau sera modifié !
// equivalent a
for (int i = 0; i < array.size(); i++)
    array[i] *= 2;
```

Vous voyez que c'est beaucoup plus lisible avec des iterateurs et la notation simplifié !

**Important** : vous ne _devriez_ pas modifiez un objet sur lequel vous êtes en train d'iterez.

```cpp
for (auto it = array.begin(); it != array.end(); it++ )
    array.erase(it);
// Erreur ! it est invalidé car on vient de supprimer l'element qu'il désignait !
```

## Supprimer des elements d'un vector

Il est possible de supprimer des element d'un vector a l'aide d'iterateur

```cpp
std::vector<int> array;
for (int i = 0; i < 500; i++) array.push_back(i);

array.erase(array.begin()); // on efface le 1ere element !
array.erase(array.begin() + 5); // On efface le 6eme element !

array.erase(array.begin(), array.begin() + 20); // On efface les elements [1,21) ! (l'element de fin n'est pas compris)
```