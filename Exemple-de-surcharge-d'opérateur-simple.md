Une excellente pratique est de déclarer manuellement 6 fonctions particulières à chaque fois que l'on crée une classe. Je vais présenter une implémentation basique de 4 de ces fonctions. Les deux dernières font appel à la sémantique de mouvement et seront traitées dans la section avancée sur la mémoire.

Nous allons réaliser une `classe Fraction` :

```cpp
// Fraction.hpp
#include <iostream>


class Fraction {
private:
  double m_dividende;
  double m_diviseur;

public:
  // les 4 fonctions a implémenter
  Fraction(double const dividende = 0, double const diviseur = 0); // Constructeur
  ~Fraction(); // Destructeur
  Fraction(Fraction const& val); // Constructeur de copie
  Fraction& operator=(Fraction const& val); // Assignation de copie

  // Exemple d'opérateur
  Fraction operator*(Fraction const& val);
  Fraction operator/(Fraction const& val);
  Fraction operator+(Fraction const& val);
  Fraction operator-(Fraction const& val);

  // Fonction utilitaire
  void afficher() const;
}
```
## Constructeur et destructeur 
Pour le constructeur et le destructeur, rien de particulier :

```cpp
// Fraction.cpp
Fraction::Fraction(double dividende, double diviseur) : m_dividende(dividende), m_diviseur(diviseur)
{
}

Fraction::~Fraction() 
{
// on n'a rien a détruire, on peut laisser vide
}
```
## Constructeur de copie

Le constructeur de copie est une méthode très importante, elle peut être appelée dans un return de fonction par exemple. Même chose pour l'assignation de copie.

Ici, nous allons économiser du code en fusionnant les deux
```cpp
// Fraction.cpp
Fraction::Fraction(Fraction const& val)
{
  *this = val; // on fait directement appel a l'assignation de copie
}
Fraction& Fraction::Fraction operator=(Fraction const& val)
{
  m_dividende = val.m_dividende;
  m_diviseur = val.m_diviseur;
}
```
## Addition
```cpp
Fraction Fraction::operator+(Fraction const& val)
{
  Fraction resultat;
  if (val.diviseur != m_diviseur)
  {
    resultat.m_diviseur = m_diviseur * val.m_diviseur;
    resultat.m_dividende = m_dividende * val.m_diviseur;
    resultat.m_dividende += val.m_dividende * m_diviseur;
  } else {
    resultat.m_diviseur = m_diviseur;
    resultat.m_dividende = m_dividende + val.m_dividende;
  }
  return resultat;
}
```

## Soustraction
```cpp
Fraction Fraction::operator-(Fraction const& val)
{
    // on peut réutiliser l'opérateur +
    return (*this) + Fraction(-val.m_dividende, val.m_diviseur);
}
```

## Multiplication
```cpp
Fraction operator*(Fraction const& val)
{
    return Fraction(val.m_dividende * m_dividende, val.m_diviseur * m_diviseur);
}
```
## Division
```cpp
Fraction operator/(Fraction const& val)
{
    // Revient à multiplier par l'inverse
    return (*this) * Fraction(val.m_diviseur, val.m_dividende);
}
```

## Affichage
```cpp
void Fraction::afficher()
{
  std::cout << dividende << "/" << diviseur;
}
```

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Pointeurs-intelligents)