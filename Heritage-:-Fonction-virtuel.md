Je vais ici présenter le concept de méthode `virtuel`. Je détaillerai plus précisément a quoi sa sert dans le cours suivant. C'est une notion très importante, ainsi je vous invite a bien relire si vous ne comprenez pas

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
Pour déclarer une méthode `virtuel`, on utilise tout simplement le mot clé `virtual`. La première utilité de telle méthode, et de permettre au classes filles de les redéfinir si nécessaire. Prenez l'exemple suivant :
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

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Heritage-:-Polymorphisme)