# **Fonction virtuel**

Je vais ici présenter le concept de méthode `virtuel`. Je détaillerai plus précisément a quoi sa sert dans le cours qui vient. C'est une notion très importante, ainsi je vous invite a bien relire si vous ne comprenez pas

```cpp
class maPersonne {
private:
  int m_age;
public:
  maPersonne(int age) : m_age(age) 
  {};

  virtual void afficher() const // <-- On déclare afficher comme une méthode virtuel
  {
    std::cout << "J'ai " << m_age << " ans !";
  };
}
```
Pour déclarer une méthode `virtuel`, on utilise tout simplement le mot clé `virtual`. La première utilité de telle méthodes, et de permettre au classes filles de les redéfinir si nécessaire. Prenez l'exemple suivant :
```cpp
class monEtudiant : public maPersonne {
private:
  int m_nEtu;
public:
  monEtudiant(int age, int numeroEtudiant) : maPersonne(age), m_nEtu(numeroEtudiant)
  {};

  virtual void afficher() const // <-- On redéfinit la méthode afficher() hérité de la classe maPersonne
  {
    std::cout << "J'ai " << m_age << " ans ! Mon numéro est " << m_nEtu;
  };
}
```
```cpp
maPersonne machin(55);
monEtudiant Thukisdo(-1, -1);

machin.afficher(); // on utilise maPersonne::afficher();
Thukisdo.afficher(); // on utilise monEtudiant::afficher();
```
Le mot clé `virtual`, permet donc au classe fille d'avoir un fonctionnement différent de leur classe mère, tout en implémentant toute leur fonctionnalités. La classe maPersonne peut avoir une méthode `monTitre()`, `monAge()` et `monTravail()` qui seront redéfinis ("Override") par `monEtudiant` pour modifier leur affichage par exemple.

# **Polymorphisme**

Nous allons voir ici la principal utilité des fonctions `virtual`

```cpp
maPersonne a(50);
monEtudiant Thukisdo(-1, -1);

maPersonne* pointeur = &Thukisdo; // Bien comprendre ce que cette ligne veut dire

pointeur->afficher(); // Quelle fonction est appeler ici ?
                      // pointeur est de type maPersonne*, donc maPersonne::afficher() en toute logique
```
`> j'ai -1 ans ! mon numéro est -1 !`

C'est `monEtudiant::afficher()` qui est appeler ! Même si `pointeur` est de type `maPersonne*`. _pourquoi ?_

Ce processus s'appelle `Polymorphisme`, ou `dynamic binding`.

Lorsque vous appelez une méthode en utilisant un `pointeur` (ou une `référence`), votre programme va appeler la `méthode` qui correspond au type du `pointeur`


Avec une `méthode` `virtual`, **en utilisant `un pointeur` (ou une `référence`)**, votre programme va chercher, parmi les classes filles, quel `méthode` appeler. C'est le `dynamic binding` ou `Late binding`.

```cpp
#include <vector>
class groupeTD {
private :
  std::vector<maPersonne*> tableauPersonne;
public:
   groupeTd()
   {
      tableauPersonne.push_back(new monProfesseur(50, "Math");
      tableauPersonne.push_back(new monEtudiants(20, 21869420);
      tableauPersonne.push_back(new monEtudiants(20, 99999999);
      // Il faudra penser a libérer la mémoire !
   }
   void afficher()
   {
       for(int i = 0; i < tableauPersonne.size(); i++)
          tableauPersonne[i]->afficher();//
   }
}
```
```bash
$> Je suis un professeur ! j'ai 50 ans ! Je fais des Math !
$> j'ai 20 ans ! je suis numéro 21869420 !
$> j'ai 20 ans ! je suis numéro 99999999 !
```
Au lieu d'avoir un tableau étudiants et un tableau de professeur, on utilise le polymorphisme pour appeler les bonnes méthodes. 

Un tableau rempli d'objet différent est appelé `Collection hétérogène`


Aussi puissant que soit cet fonctionnalité, elle n'est pas gratuite. Comme dit précédemment, lors du polymorphisme, votre programme va devoir chercher quelle fonction appeler. En général, Il fait cette recherche en utilisant un structure qu'on appelle `vtable`. C'est une table répertoriant toutes les fonctions `virtuel` d'une classe. Cette recherche représente un coût non négligeable lorsque vous effectuez des appel a une méthode polymorphe de manière intensive.

***

## **Exemple :** Visiteur


```cpp
class monVisiteur {
public:
  void visit(maPersonne const& personne)
  {
     std::cout << "C'est une personne !" << std::endl;
  }
  void visit(monEtudiant const& etudiant)
  {
     std::cout << "C'est un etudiant !" << std::endl;
  }
  void visit(monEnfant const& enfant) 
  {
     std::cout << "C'est un enfant !" << std::endl;
  }
};
```
```cpp
class maPersonne {
private:
   int m_age;
public
   maClasse(int age) : m_age(age) {};
   virtual void accept(monVisiteur& visiteur) const 
   {
      visiteur.visit(*this); // Va appeler la méthode visit(maPersonne&);
   }
}
```
```cpp
class monEtudiant : public maPersonne {
public:
   monEtudiant(int age) : maPersonne(age) {};
   virtual void accept(monVisiteur& visiteur) const 
   {
      visiteur.visit(*this); // Va appeler la méthode visit(monEtudiant&);
   }
};
```
```cpp
class monEnfant : public maPersonne {
public:
   monEnfant(int age) : maEnfant(age) {};
   virtual void accept(monVisiteur& visiteur) const 
   {
      visiteur.visit(*this); // Va appeler la méthode visit(monEnfant&);
   }
};
```
```cpp
int main
{
   monVisiteur visiteur;
   std::vector<maPersonne*> tableau;
   for (int i = 0; i < 3; i++) tableau.push_back(new maPersonne(i));
   for (int i = 0; i < 3; i++) tableau.push_back(new monEtudiant(i));
   for (int i = 0; i < 3; i++) tableau.push_back(new monEnfant(i));

   for (int i = 0; i < tableau.size(); i++)
      tableau[i]->accept(visiteur); // on utilise le polymorphisme pour appeler la bonne méthode visit(...);
}
```
```bash
> C'est une personne !
> C'est une personne !
> C'est une personne !
> C'est un Etudiant !
> C'est un Etudiant !
> C'est un Etudiant !
> C'est un Enfant !
> C'est un Enfant !
> C'est un Enfant !
```
Pour voir le code en action : [OnlineGDB](https://onlinegdb.com/Bk83WlSUD)
***


**_**Pour résumer :**_**

Le `polymorphisme` permet d'appeler la `méthode d'une sous-classe`, a partir d'un `pointeur` ou d'une `référence` vers une `classe parente`.

Pour cela, il faut deux éléments :
* Un `pointeur` (ou `référence`) vers un `objet`
* déclarer une `méthode` comme `virtual`

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Classe-abstraite)