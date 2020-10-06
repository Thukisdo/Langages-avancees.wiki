
# **Heritage**
De la même manière qu'en java, une classe peut hériter d'une autre

```cpp
class maPersonne 
{...};

class monEtudiant : public maPersonne
{...};
```

On dit qu'un `Etudiant` est une `sous-classe` de `Personne`, ou une `spécification` de `Personne`. Si l'héritage est public, on dit que `Etudiant` **_est_** une `Personne`.

Autrement dit, un `Etudiant` hérite de tous les membres d'une Personne (ses attributs nom, prénom, date de naissance), mais possède aussi des membres qui lui sont propres (un numéro étudiant, un montant de bourse).

## Exemple

```cpp
class maPersonne 
{
private:
     int m_age;
     std::string m_prenom;
     std::string m_nom;
public:
     void afficheNom()
     {
          std::cout << m_prenom << " " << m_nom;
     }
};

class monEtudiant : public maPersonne
{
private:
     int m_bourse
     int m_numero_etudiant
public:
     void affiche()
     {
          afficherNom();
          std::cout << m_bourse << " " << m_numero_etudiant;
     }
};
```
Vous pouvez voir que la classe `monEtudiant` appelle la méthode `afficherNom()`, qu'elle hérite de la classe `Personne`.

# Visibilité

Il est nécessaire d'indiquer si la `classe mère` est `private`,`public` ou `protected`. Cela change la visibilité des membres hérités de la classe mère : si la classe mère est declarée `private`, tous ses membres deviennent `private` dans la classe fille. Si elle est déclarée `public`, les membres ont la même visibilité dans la classe mère et dans la classe fille.

Une classe fille ne peut pas accéder au membre `private` de la classe mère.


Les visibilités sont résumées ici


![Tableau des visibilité](https://user.oc-static.com/files/385001_386000/385915.png)

A titre d'information, vous pouvez vous contentez d'utiliser `public`, les utilisations de `private` et `protected` lors de l'héritage sont très peu fréquentes. Pour ceux qui veulent s'attarder sur ce sujet, je vous invite a consultez [ce lien](http://www.gotw.ca/publications/mill06.htm)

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
Un membre `protected` est accessible par toutes les sous-classes.
```cpp
maPersonne foo;
foo.variable_public = 5; // ici `variable_public` est accessible de l'extérieur

monEtudiant Thukisdo;

Thukisdo.variable_public = 5; // Erreur ! la classe mère `maPersonne` est declarée protected dans la classe fille 
                              // `monEtudiant`
```

# **Constructeur de la classe mère**

Il est en général nécessaire d'appeler le constructeur de la classe mère à l'intérieur de la classe fille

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
  monEtudiant(int age) : maPersonne(age) {...}; // on appelle donc le constructeur de la classe mère
}
```

# **Héritage multiple**

Il est possible de réaliser de **`l'héritage multiple`**, dans quel cas, la `classe fille` hérite de tous les `attributs` et de toutes les `méthodes` de toutes ses `classes parentes`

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
  // on appelle donc les constructeurs des classes mère
}

monEtudiant Thukisdo(-1, 69);
Thukisdo.galoper(); // pas de prob, monCheval est public dans la classe fille monEtudiant
```

# _**Pour résumer**_

* Une classe peut `hériter` d'une ou plusieurs `classes mère`.
* Une classe `hérite` de tous les `membres` de ses `classes mère`.
* Il est possible de changer la visibilité des membres des `classes mères` avec `private`, `protected` ou `public`
* Il est possible d'appeler les `constructeurs` des `classes mères` à l'aide d'une `liste d'initialisation`


> [**Exemple de classes**](https://github.com/Thukisdo/Langages-avancees/wiki/Exemple-de-classes)

[→ Passer au cours Intermédiaire](https://github.com/Thukisdo/Langages-avancees/wiki/Template,-genericit%C3%A9)