# **Compilation**
**La compilation est identique au C**, mais on utilisera un compilateur c++ (comme `g++` par exemple). 

De plus, on utilisera les extentions `.cpp` ou `.cc`, et `.hpp` ou `.hh`

`.cpp` et `.cc` sont strictement identiques, ce n'est qu'une question de norme. Votre programme compilera peu importe lequel vous choisissez.

## **Exemple**

```bash
g++ main.cpp -o main
```
```bash
g++ main.cpp maClasse.cpp -o main
```
```bash
g++ -c maClasse.cpp -o maClasse.o
g++ main.cpp maClasse.o -o maClasse.o
```

# Flags

De meme qu'en C, il est possible de rajouter des `flags` au moments de la compilation :

* -std=c++17 pour préciser la version de c++
* -g pour activer les information de debug
* -c pour ne pas faire d'éditions de liens
* -O2 pour activer l'optimisations au niveaux 2
* -o <fichier> pour préciser le nom du fichier de sortie
* etc...

La plupart des flags disponible pour le C existe en c++.


[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Librairie-Standard)