# Classe abstraite

En orienté objet, il existe un type spéciale qu'on appelle `interface`.

Une interface décrit le comportement d'un objet, sans pour autant implémenter ses fonctionnalités.

En C++, on parle de `classe Abstraite`.

## Exemple

Prenons l'exemple des classes carré, triangle et rectangle. En réfléchissant, on pourrait créer une classe mère `Forme`, dont hériterait ces 3 classes. Mais a quoi ressemblerait une tel classe ? Peut on créer un objet de type forme ? Je sait ce qu'est un carré, un rectangle ou un rond, mais une `Forme` ?

Ca a très peu de sens que d'instancier un objet de type `Forme` : il ne décrit rien de concret !

Par contre, une `Forme` décrit comment devrait se comporter un objet : un carré ou un triangle devrait avoir le même comportement, seule leur affichage devrait changer. `Forme` est donc une `interface`

## Fonction virtuelle pure

Pour créer une `classe abstraite`, il suffit de déclarer **au moins une** méthode comme `virtuelle pure`, comme ceci :

```cpp
class Forme
{
public:
   virtual void deplacer(int x, int y) = 0;
}
```
Vous pouvez voir qu'il s'agit de la combinaison du mot clé `virtual` avec le `= 0`.

Une classe qui comporte une `fonction virtuelle pure` ne peut pas être instancié, même si elle a un constructeur.

```cpp
   Forme test; // Erreur ! Impossible de créer un objet abstrait
```

# Héritage

L'objectif est bien sur `d'hériter` d'une `classe abstraite`, puis de redéfinir ses `méthodes` :

```cpp
class Rectangle : public Forme {
public:
   virtual deplacer(int x, int y) {...};
}
```

# Polymorphisme

Même si il n'est pas possible d'instancier une `classe abstraite`, il est tout a fait possible de l'utiliser pour réaliser du `polymorphisme` :

```cpp
std::vector<Forme*> tableau;
for(int i = 0; i < 3; i++) tableau.push_back(new Rectangle(0, 0, i, i));
for(int i = 0; i < 3; i++) tableau.push_back(new Triangle(-i,0, 0,i, i,0));
for(int i = 0; i < 3; i++) tableau.push_back(new rond(0, 0, i));

for(int i = 0; i < tableau.size(); i++)
    std::cout << tableau[i].afficher();
```
On peut créer un tableau de `Forme`*, même si on ne peut pas créer de `Forme` en soit !

# **_Pour résumer_**

- En c++, une interface s'appelle classe abstraite
- Une classe abstraite possède au moins une méthode `virtuelle pure`
- Il est impossible de créer un objet de classe abstraite
- On peut créer des pointeurs ou des référence vers une classe abstraite