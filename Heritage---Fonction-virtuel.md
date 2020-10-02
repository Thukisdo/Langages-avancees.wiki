Il est possible de déclarer une fonction comme `virtuel` avec le mot clé `virtual`.

```cpp
class maPersonne {
private:
  int m_age;
public:
  maPersonne(int age) : m_age(age) 
  {};

  virtual void afficher() const 
  {
    std::cout << "J'ai " << m_age << " ans !";
  }
}
```
Cette fonction peut s'utiliser comme n'importe quelle autre, elle sert a indiquer au compilateur et aux classes filles qu'elle **devrait** redéfinir cet fonction.
```cpp
class monEtudiant {
private:
  int m_nEtu;
public:
  monEtudiant(int age, int numeroEtudiant) : maPersonne(age), m_nEtu(numeroEtudiant)
  {};

  virtual void afficher() const 
  {
    std::cout << "J'ai " << m_age << " ans ! Mon numéro est " << m_nEtu;
  }
}
```
```cpp
maPersonne machin(55);
monEtudiant Thukisdo(-1, -1);

machin.afficher(); // on utilise maPersonne::afficher();
Thukisdo.afficher(); // on utilise monEtudiant::afficher();
```
Le mot clé `virtual`, dans **cet utilisation**, sert uniquement d'indicateur pour le programmeur.

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Heritage---Polymorphisme)