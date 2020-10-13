# Généricité 

Le concept de généricité est assez simple : au lieu d'écrire un code identique qui change selon le type d'argument, on écrit une seule fonction qui accepte tout les arguments ! En c++, on appelle cela un `template`

## Exemple

```cpp
template<typename T>
void f(T a)
{
  std::cout << a;
}

f(5); // apelle f(int)
f("Je suis une std::string"); // appelle f(string)
f('c'); // appelle f(char)
```

Vous voyez que au lieu d'écrire 3 fonctions différentes, on a écrit **une** `fonction générique` qui accepte tout les types.

## Fonctionnement

Pour créer une fonction générique, il faut précéder le nom de la fonction du mot clé `template<>`. A l'intérieur des `<>`, on va indiquer le nom des types que notre fonction prendra en arguments.

```cpp
template<typename T, typename X>
void f(T a, X b) {...};
```
Ici, la fonction `f` prendra en arguments deux types, un type `X`, et un type `T`

Votre compilateur s'occupera de générer les différentes versions de `f` en remplaçant `X` et `T` par de vrais type.

```cpp
f(5, 5.0); // Le compilateur créera une fonction f, avec T = int, et X = float
```

# Restriction

Votre compilateur ne peut pas cependant faire n'importe quoi. En effet, il faut que les types soit compatible avec le corps de la fonction :
```cpp
template<typename T, typename X>
void f(T a, X b)
{
  a + b;
}
f(5, "a"); // Erreur ! Aucun `template` valide trouvé : pas d'opérateur '+' entre les types <int> et <std::string>
```

Le compilateur va effectuer de la `déduction de type`. Cette notion sera très importante plus tard.

# Classe générique

De la même manière qu'il est possible de créer des Template de fonctions, on peut créer des Template de classe.

```cpp
template<typename T>
class monTableau {
private:
    T* m_tableau;
    int m_taille;
public:
    ...
}
```
Ici, le template monTableau permettrait de gérer tout les types de tableau ! C'est bien plus efficace que d'écrire `monTableauEntier` puis `monTableauFlottant` etc...

Parfois, il arrive qu'on veuille donner des noms a des template particulier :

```cpp
typedef monTableau<int> tableauEntier;
```
Ici, cela permettrait de créer des objet de type `tableauEntier` au lieu de devoir écrire `monTableau<int>` a chaque fois !
[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Exception-et-gestion-d'erreurs)