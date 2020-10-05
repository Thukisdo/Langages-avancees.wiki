On va définir les classes Etudiant, Personne et Cheval. On va bien sur se contenter de quelque chose de très simple, mais qui résumera toutes les notions vus précédemment.

# Personne

```cpp
// maPersonne.hpp
class maPersonne {
private:
   int m_age;
   std::string m_nom;
   std::string m_prenom;

public:
   maPersonne(int const& age, std::string const& nom, std::string const& prenom);
   // Le constructeur prend en paramètre des référence constante
   // - Constante car on ne va pas modifier ces valeurs
   // - référence pour éviter de faire des copies inutile

   void afficher() const;
   // on déclare la méthode en const car l'affichage ne devrait pas modifier la classe
};
```
```cpp
// maPersonne.cpp

maPersonne::maPersonne(int const& age, std::string const& nom, std::string const& prenom) : m_age(age), m_nom(nom), m_prenom(prenom)
{

}

void maPersonne::afficher()
{
   std::cout << "Je suis " << m_nom << " " << m_prenom << " et j'ai " << m_age << " ans !\n"; 
}
```

# Cheval

```cpp
// monCheval.hpp
class monCheval {
private:
   int m_age;
   std::string m_prenom;
   std::string m_couleur;

public:
   monCheval(int const& age, std::string const& prenom, std::string const& couleur);
   void galoper() const;
};
```
```cpp
// monCheval.cpp
monCheval::monCheval(int const age, std::string const& prenom, std::string const& couleur) : m_age(age), m_prenom(prenom), m_couleur(couleur)
{

}

void monCheval::galoper()
{
   std::cout << "HEUEHUEHHEUE" << " JE SUIS UN CHEVAL !\n"
}
```

# Etudiant

```cpp
// monEtudiant.hpp
class monEtudiant : public monCheval, public maPersonne {
private:
   int m_bourse;
   int m_numero_etudiant;

public:
   monEtudiant(int const age, std::string const& nom, std::string const& prenom, int const bourse, int const m_numero);
   void afficherTout() const;
};
```
```cpp
// maPersonne.cpp

monEtudiant(int const age, std::string const& nom, std::string const& prenom, int const bourse, int const numero) :
maPersonne(age, nom, prenom), m_bourse(bourse), m_numero_etudiant(numero)
{

}

void maPersonne::afficherTout()
{
   afficher();
   std::cout << "Je suis aussi étudiant ! j'ai une bourse de " << m_bourse << " et je suis numéro " << m_numero_etudiant << std::endl;
   galoper();
}
```