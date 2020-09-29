## Compilation

**La compilation est identique qu'en C**, mais on utilisera un compilateur c++ (comme `g++` par exemple). 

De plus, on utilisera les extentions `.cpp` ou `.cc`, et `.hpp` ou `.hh`

`.cpp` et `.cc` sont strictement identiques, ce n'est qu'une questions de norme. Votre programme compilera peut importe lequel vous choisissez.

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

[Suivant](https://github.com/Thukisdo/Langages-avancees/wiki/Librairie-Standard)