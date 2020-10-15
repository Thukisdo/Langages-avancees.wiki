# Liste, Pile et File
La librairie standard propose aussi des conteneurs utilisant des listes chainée.
Par default, les liste chainés sont à doublement chainées, mais il existe
aussi des variations simple.
## Liste

```cpp
#include <list>

std::list<int> tmp;
for (int i = 0; i < 100; i++) tmp.push_back(i);

tmp.pop_front();
tmp.pop_back();
tmp.erase(tmp.begin(), tmp.begin() + 20);
tmp.sort();

std::list<int> liste2;

liste2.splice(liste2.begin(), tmp, tmp.begin(), tmp.begin() + 20);
// Déplace [1,21) de tmp au début de liste2

tmp.reverse();

liste2.sort();
tmp.sort();
tmp.merge(list2);
```

Vous pouvez voir qu'on retrouve certaines méthodes des `std::vector` ! C'est normale, les deux héritent
de l'interface `Container`.

Je ne vais pas trop aller en détails, car elles sont assez similaire aux vector dans leurs utilisations.
Vous pouvez retrouver la Doc' complete [ici](http://www.cplusplus.com/reference/list/list/?kw=list)

## Forward list
Il existe des variations de `std::list`, notamment les `std::forward_list`, qui sont des listes simplement chainées.
Pour accéder a un élément en position `i`, il est donc nécessaire `d'iterer` jusqu'a `i`.

```cpp
#include <forward_list>

std::forward_list<int> tmp;
for (int i = 0; i < 500; i++) tmp.push_front(i); // on insere en début de liste

// on veut acceder a l'element en position 499
auto it = tmp.begin();
for(int i = 0; i < 500; i++)
    it++;
std::cout << *i;
std::cout << tmp[499]; // Erreur ! pas d'opérateur [] pour forward_list
```
Vous pouvez retrouver la Doc' complete [ici](http://www.cplusplus.com/reference/forward_list/forward_list/)

# Pile/Stack

La std propose des classes pile et file, nommée `Stack` & `Queue`. Elle corresponde à un fonctionnement classique de ces
deux structures de données.

```cpp
#include <stack>

std::stack<int> tmp;
tmp.push(5);
tmp.push(10);

while (!tmp.empty())
{
    int valeur = tmp.top(); // On recupere la valeur du dessus
    tmp.pop(); // On supprime la valeur
    std::cout << valeur;
}
```
```
10
5
```
Vous pouvez retrouver la Doc' complete [ici](https://en.cppreference.com/w/cpp/container/stack)

# File/Queue

Les files sont nommée `queue`
```cpp
#include <queue> // Moi aussi ca me fait rire

std::queue<int> tmp;
tmp.push(5);
tmp.push(10);

while (!tmp.empty())
{
    int valeur = tmp.front(); // On recupere la valeur du dessus
    tmp.pop(); // On supprime la valeur
    std::cout << valeur;
}
```
```
5
10
```

Vous pouvez retrouver la Doc' complete [ici](https://en.cppreference.com/w/cpp/container/queue)