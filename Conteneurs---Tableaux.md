# Tableaux

Grace aux template, la librairie standard définie un certains nombre de classe générique permettant de manipulez
des tableaux, des listes, etc.

Ces classes sont nommées `Conteneurs`. En général, il est plus rentable d'utiliser ces conteneurs plutôt que de
redéfinir des types a la main.

De plus, il est jugé comme mauvais d'utiliser des tableaux comme en C.
```cpp
int* tableau = new int[500]; // C'est du c, pas du c++ !
```
Dans la pratique, les conteneurs utilise des pointeur en interne.

# Tableaux Statique - Array

La classe `std::array` correspond a un tableau statique : c'est un tableau dont la taille
est donné a la création et **ne peut pas être modifié** !
```cpp
#include <array>

std::array<int, 500> tableau;
```

Important, ici `std::array` est une classe, et non pas un `pointeur` :

```cpp
char* tableau = new char[500];
char* tableauDeux = tableau; // Ici, les deux pointeurs désigne la meme mémoire
// tableau == tableauDeux

std::array<int, 500> array;
std::array<int, 500> arrayDeux = array;
// Attention !! ici, on fait une copie d'array
// array =/= arrayDeux
```

Cela est très important au niveau des fonctions :
```cppp
void afficher(char* tableau, int taille)
{...}

void afficher(std::array<int, 500> array)
{...}

char* tableau = new char[500];
std::array<int, 500> array;

afficher(tableau); // Ici, tableau est afficher directement
afficher(array); // Attention !! ici arrray va etre copier puis envoyer a afficher()
```

Pour résoudre cela, on utilise souvent des `références` :
```cpp
void afficher(std::array<int, 500> const& array)
{...}

afficher(array); // Ici, on envoi une réference vers array, pas de copie :D
```

Vous apprendrez très vite à travailler principalement avec des références !

**Important** : La mémoire sera toujours contigu dans un `std::array`
```cpp
std::array<std::array<int, 500>, 500> tableau;
```
Ici, les 500 tableaux seront contigus en mémoire : les `std::array` sont donc très performants !

Vous retrouverez la Doc' de `std::array` [ici](https://en.cppreference.com/w/cpp/container/array)

# Tableaux dynamique

La classe `std::vector` correspond a un tableau dynamique : sa taille va augmenter ou diminuer au besoins !


**Important** : quand vous inserez un élement dans un vector, la taille du tableau ne va pas augmenter de 1 ! En effet, pour
éviter de faire trop de réallocation, la taille du tableau interne va **doubler** _(dépend de la librairie)_ a chaque expansion !

```cpp
std::vector<int> tableau;
tableau.push_back(1) // expansion vers taille=1
tableau.push_back(1) // expansion vers taille=2
tableau.push_back(1) // expansion vers taille=4
tableau.push_back(1)
tableau.push_back(1) // expansion vers taille=8
tableau.push_back(1)
...
tableau.push_back(1) // expansion vers taille=16
...
tableau.push_back(1) // expansion vers taille=32
...
tableau.push_back(1) // expansion vers taille=64
```


Il est aussi possible de controller manuellement la taille du tableau.

```cpp
tableau.shrint_to_fit();
// la taille du tableau est réduite pour correspondre au nombre d'elements
tableau.reserve(400)
// le tableau s'aggrandis (si nécessaire) pour avoir 400 element
```
```cpp
std::vector<monEtudiant> tableau = {monEtudiant("Thukisdo",20, -1)};

for (int i = 0; i < tableau.size(); i++)
    tableau[i].afficher();
```

Vous retrouverez la Doc' de `std::vector` [ici](https://en.cppreference.com/w/cpp/container/vector)

Attention avec les `std::vector`, lors d'une insertion, les valeurs sont **copiés**

```cpp
monEtudiant Thukisdo("Thukisdo", 20, -1);
std::vector<monEtudiant> tableau;

tableau.push_back(Thukisdo);

tableau[0].setPrenom("Thusekido");

Thukisdo.afficher() // "Je suis Thukisdo !"
tableau[0].afficher(); // "Je suis Thusekido !"
// tableau[0] =/= Thukisdo
```
Cela peut parfois poser problème, notamment lorsque les copies sont chère, Imaginez un tableau de tableau :
```cpp
std::vector<std::vector<Etudiant>> groupeTd;
std::vector<Etudiant> nouveauTD;


for (int i = 0; i < 5; i++)
{
    for (int j = 0; j < 30; j++)
        nouveauTD.push_back(Etudiant::aleatoire());
    groupeTd.push_back(nouveauTD);
    nouveauTD.clear();
}
```
Ici, on crée un tableau contenant 5 groupes de TD. Chaque groupe de TD est un tableau de 30 étudiants.
Vous pouvez voir que lorsqu'on ajoute le nouveauTD, on doit :
* Augmenter la taille de groupeTd si nécessaire
* Créer un nouveau tableau dans groupeTd
* Copier chaque element de nouveauTD dans groupeTd

Il serait beaucoup plus rentable de faire comme suit :

```cpp
std::vector<std::vector<Etudiant>> groupeTd;

groupeTd.reserve(5);
for (int i = 0; i < 5; i++)
{
    for (int j = 0; j < 30; j++)
        groupeTd[i].push_back(Etudiant::aleatoire());
}
```
Ici, on ne ferait qu'une seule allocation pour groupeTd, et aucune copie par la suite.
