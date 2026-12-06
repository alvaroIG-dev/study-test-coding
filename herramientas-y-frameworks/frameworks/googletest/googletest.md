# GoogleTest

**Tipo:** Framework — unitario
**Lenguaje:** C++
**Referencia oficial:** [google.github.io/googletest](https://google.github.io/googletest/)

## Qué es

El framework de test para C++ de Google. Proporciona aserciones ricas, test death, matchers, mocking (GoogleMock) y parametrización.

## Características

- Macros `TEST`, `TEST_F` (fixtures), `TEST_P` (parametrizados).
- Aserciones `EXPECT_EQ`, `ASSERT_*`, `EXPECT_THROW`.
- Matchers (`ElementsAre`, `HasSubstr`, etc.).
- GoogleMock para mocking de interfaces.
- Test de muerte (`EXPECT_DEATH`) y reportes XML.

## Ejemplo básico

```cpp
#include <gtest/gtest.h>

int suma(int a, int b) { return a + b; }

TEST(CalculadoraTest, SumaDosNumeros) {
    EXPECT_EQ(suma(1, 2), 3);
}

TEST(CalculadoraTest, SumaParametrizada) {
    struct Caso { int a, b, r; };
    Caso casos[] = {{1, 2, 3}, {5, 5, 10}, {-1, 1, 0}};
    for (auto& c : casos) {
        EXPECT_EQ(suma(c.a, c.b), c.r);
    }
}
```

## Enlaces

- Documentación: https://google.github.io/googletest/
