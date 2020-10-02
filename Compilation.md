# **Compilation**
**La compilation est identique au C**, mais on utilisera un compilateur c++ (comme `g++` par exemple). 

De plus, on utilisera les extentions `.cpp` ou `.cc`, et `.hpp` ou `.hh`

`.cpp` et `.cc` sont strictement identiques, ce n'est qu'une question de norme. Votre programme compilera peu importe lequel vous choisissez.

# **Exemple**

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

[→ Cours suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Librairie-Standard)