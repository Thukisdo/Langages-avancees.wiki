# Auto
Le mot clé `auto` permet d'effectuer de la déduction de type, de la même manière qu'un `template`.

Cependant, on l'utilise pour déduire le type d'une variable selon le contexte :

```cpp

std::chrono::time_point<std::chrono::high_resolution_clock> tmp = std::chrono::high_resolution_clock::now();

// peut s'écrire

auto tmp = std::chrono::high_resolution_clock::now();

// ou encore

using namespace std::chrono;

auto tmp = high_resolution_clock::now();

```

Il est conseillé d'utiliser le mot clé `auto` pour simplifier du code très lourd en syntaxe, mais il ne faut pas en abuser, ou cela risque de perdre le lecteur car il ne saura pas le type de chaque variable :

```cpp
auto a = 5; // a est il un char ? un short ? un int ? un long ?
auto a = 5.0; // a est il un float ? un double ?
auto a = 255; // a est il un short ? un unsigned short ?

auto Thukisdo = "bg"; // Thukisdo est-il un std::string ? une Personne ?
```

# Référence et pointeur

Il est bien sur possible de combiner auto avec la notion de référence ou de pointeur

```cpp
int a = 404;
auto b = a; // Ici, auto se transforme en `int`


auto* ptr = &a; // ici, auto se transforme en int*
auto& c = a; // Ici, auto se transforme en `int&`

```

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Classes,-objet-et-structure)