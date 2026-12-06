# Catch2

**Tipo:** Framework — unitario
**Lenguaje:** C++
**Referencia oficial:** [github.com/catchorg/Catch2](https://github.com/catchorg/Catch2)

## Qué es

Framework de test moderno para C++ con una sintaxis BDD-style ligera y aserciones expresivas, basado en un único header (v2) o librería (v3).

## Características

- `TEST_CASE` con tags y secciones `SECTION`.
- Aserciones con descomposición: `REQUIRE`, `CHECK`, `REQUIRE_THROWS`.
- Generadores de datos y `TEMPLATE_TEST_CASE`.
- Matchers y reportes legibles.
- Soporta BDD con `SCENARIO`/`GIVEN`/`WHEN`/`THEN`.

## Ejemplo básico

```cpp
#include <catch2/catch_test_macros.hpp>

int suma(int a, int b) { return a + b; }

TEST_CASE("suma dos números", "[calculadora]") {
    REQUIRE(suma(1, 2) == 3);
    CHECK(suma(5, 5) == 10);
}

TEST_CASE("parametrizado", "[calculadora]") {
    auto [a, b, r] = GENERATE(table<int, int, int>({
        {1, 2, 3}, {5, 5, 10}, {-1, 1, 0}
    }));
    REQUIRE(suma(a, b) == r);
}
```

## Enlaces

- Documentación: https://github.com/catchorg/Catch2/blob/devel/docs/Readme.md
