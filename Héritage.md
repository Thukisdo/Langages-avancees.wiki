

De la même manière qu'en java, une classe peut hériter d'une autre

```cpp
class maPersonne 
{...};

class monEtudiant : public maPersonne
{...};
```

Contrairement au java, le c++ supporte l'héritage multiple

```cpp
class maPersonne {...};
class monCheval {...};

class monEtudiant : public maClasse, public monCheval 
{...};
```

Il est nécessaire d'indiquer si la classe mère est `private` ou `public`. Si la classe est `private`, alors ses méthode ne seront pas accessible depuis l'extérieur de la classe fille.

```cpp
class maPersonne {
private:
  int variable_privé;
protected:
  int variable_protected;
public:
  int variable_public;
};

class monEtudiant : private maPersonne { // <-- On déclare ici la classe mère comme 'private'
public:
  void f()
  {
    variable_privé = 5; // Erreur ! `variable_privé` n'est pas acessible depuis `monEtudiant`
    variable_protected = 5;
    variable_public = 5;
  }
};
```
Un membre `protected` est acessible par toutes les sous classe. C'est un `private` plus tolérant.
```cpp
maPersonne foo;
foo.variable_public = 5; // ici `variable_public` est accessible de l'exterieur

monEtudiant Thukisdo;

Thukisdo.variable_public = 5; // Erreur ! la classe mère `maPersonne` est declaré privé dans la classe fille 
                              // `monEtudiant`
```
On dit qu'un `Etudiant` est une sous-classe de `Personne`.


Autrement dit, un `Etudiant` a toute les propriétés d'une personne (un nom, un prénom, une date de naissance...), mais aussi des attributs spécifique, comme son numéro étudiant, sa bourse d'étude, etc...

Je ne vais pas détailler précisément la notion d'héritage, car elle a été étudié en programmation orienté objet l'année derniere.

Je vais cependant entrer dans les détails spécifique au c++

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Heritage---Fonction-virtuel)