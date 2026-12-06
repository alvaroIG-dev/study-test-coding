# CppUTest

**Tipo:** Framework — unitario
**Lenguaje:** C / C++
**Referencia oficial:** [cpputest.github.io](https://cpputest.github.io/)

## Qué es

Framework de test para C y C++ enfocado a sistemas embebidos. Ligero, portable y con soporte de mocks de funciones en C mediante CppUMock.

## Características

- Macros `TEST`, `TEST_GROUP`, `CHECK_EQUAL`, `LONGS_EQUAL`.
- Soporte nativo de C (no solo C++).
- CppUMock para mocking de funciones C.
- Detección de fugas de memoria integrada.
- Ideal para firmware y software embebido.

## Ejemplo básico

```cpp
extern "C" {
#include "calculadora.h"
}

#include "CppUTest/TestHarness.h"

TEST_GROUP(Calculadora) {};

TEST(Calculadora, SumaDosNumeros) {
    LONGS_EQUAL(3, suma(1, 2));
}
```

## Enlaces

- Documentación: https://cpputest.github.io/manual.html
