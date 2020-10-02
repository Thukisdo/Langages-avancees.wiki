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
       for(int i = 0; i < tableauPersonne.size(); i++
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


Aussi puissant que soit cet fonctionnalité, elle n'est pas gratuite. Comme dit précédemment, lors du polymorphisme, votre programme va devoir chercher quelle fonction appeler. En général, Il fait cette recherche en utilisant un structure qu'on appelle `vtable`. C'est une table répertoriant toutes les fonctions `virtuel` d'une classe. Donc, en plus d'appeler la fonction, il doit d'abord la trouver, ce qui représente un coût non négligeable lorsque vous effectuez des appel virtuel de manière intensive.

***

**_**Pour résumer :**_**

Le `polymorphisme` permet d'appeler la `méthode d'une sous-classe`, a partir d'un `pointeur` ou d'une `référence` vers une `classe parente`.

Pour cela, il faut deux éléments :
* Un `pointeur` (ou `référence`) vers un `objet`
* déclarer une `méthode` comme `virtual`

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Template,-genericit%C3%A9)