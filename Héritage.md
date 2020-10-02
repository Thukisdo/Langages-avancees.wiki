
# **Heritage**
De la même manière qu'en java, une classe peut hériter d'une autre

```cpp
class maPersonne 
{...};

class monEtudiant : public maPersonne
{...};
```

Il est nécessaire d'indiquer si la `classe mère` est `private`,`public` ou `protected`. Si la classe mère est `private`, alors ses membres, même si ils sont public en temps normal, ne seront pas accessible depuis l'extérieur de la `classe fille`.


Les visibilités sont résumés ici


![Tableau des visibilité](https://user.oc-static.com/files/385001_386000/385915.png)

```cpp
class maPersonne {
private:
  int variable_privé;
protected:
  int variable_protected;
public:
  int variable_public;
};

class monEtudiant : protected maPersonne { // <-- On déclare ici la classe mère comme 'protected'
public:
  void f()
  {
    variable_privé = 5; // Erreur ! `variable_privé` n'est pas acessible depuis `monEtudiant`
    variable_protected = 5;
    variable_public = 5;
  }
};
```
Un membre `protected` est acessible par toutes les sous classes.
```cpp
maPersonne foo;
foo.variable_public = 5; // ici `variable_public` est accessible de l'exterieur

monEtudiant Thukisdo;

Thukisdo.variable_public = 5; // Erreur ! la classe mère `maPersonne` est declaré protected dans la classe fille 
                              // `monEtudiant`
```
On dit qu'un `Etudiant` est une `sous-classe` de `Personne`.

Autrement dit, un `Etudiant` a toute les propriétés d'une `Personne` (un nom, un prénom, une date de naissance...), mais aussi des `attributs` spécifique, comme son numéro étudiant, sa bourse d'étude, etc...

# **Constructeur de la classe mère**

Il est en général nécessaire d'appeler le constructeur de la classe mère a l'intérieur de la classe fille

```cpp
class maPersonne {
private:
  int m_age;
public:
  maPersonne(int age) : m_age(age) {...};
}

class monEtudiant : public maPersonne {
public:
  monEtudiant(int age) : m_age(age) {...}; // Erreur ! m_age est privé dans ce contexte, on peut donc pas 
                                           // l'initialiser
  monEtudiant(int age) : maPersonne(age) {...}; // on Apelle donc le constructeur de la classe mère
}
```

# **Héritage multiple**

Il est possible de réaliser de **`l'héritage multiple`**, dans quel cas, la `classe fille` hérite de tous les `attributs` et de toute les `méthodes` de toutes ses `classes parente`

```cpp
class maPersonne {
private:
  int m_age;
public:
  maPersonne(int age) : m_age(age) {...};
}

class monCheval {
private:
  int m_couleur;
public:
  monCheval(int couleur) : m_(couleur) {...};
  void galoper()
  {/*<inserer bruit de cheval>*/}
}

class monEtudiant : public maPersonne, public monCheval {
public:
  monEtudiant(int age, int couleur) : maPersonne(age), monCheval(couleur) {...}; 
  // on apelle donc les constructeur des classe mères
}

monEtudiant Thukisdo(-1, 69);
Thukisdo.galoper(); // pas de prob, monCheval est public dans la classe fille monEtudiant
```

[→ Passer au cours Intermédiaire](https://github.com/Thukisdo/Langages-avancees/wiki/Template,-genericit%C3%A9)