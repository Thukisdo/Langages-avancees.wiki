
Comme en java, le c++ possède les mots blocs `try catch`, les `throw` et les `exception`.

Je ne reviendrais pas sur la gestion d'erreur en soit, uniquement sur la syntax :

```cpp

double diviser(double a, double b)
{
  if (b == 0)
    throw std::exception("Cannot divide by 0 !");
  ...
}

try {
 diviser(500, 0);

} catch (std::exception& e) {
  std::cout << e.what();
}
```

Il existe certaines `exception` prédéfinis dans la `librairie standard`. C'est le cas de std::exception, std::runtime_error, std::invalid_argument etc...

![Exemple d'exceptions](https://www.tutorialspoint.com/cplusplus/images/cpp_exceptions.jpg)

Cependant, vous pouvez définir vos propres exception en créant une classe héritant de std::exception

```cpp
class monException : std::exception {...};
```