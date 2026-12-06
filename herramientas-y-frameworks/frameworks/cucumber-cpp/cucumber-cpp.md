# Cucumber-cpp

**Tipo:** Framework — BDD
**Lenguaje:** C++
**Referencia oficial:** [github.com/cucumber/cucumber-cpp](https://github.com/cucumber/cucumber-cpp)

## Qué es

Implementación de Cucumber para C++. Ejecuta especificaciones **Gherkin** (Given/When/Then) conectadas a *step definitions* en C++ mediante macros.

## Características

- Archivos `.feature` con escenarios.
- Macros `GIVEN`, `WHEN`, `THEN` para step definitions.
- Integración con Boost.Test o GoogleTest como runner.
- Contexto compartido entre pasos.
- Útil para BDD en proyectos C++.

## Ejemplo básico

```gherkin
# features/suma.feature
Feature: Suma
  Scenario: suma básica
    Given dos números 1 y 2
    When los sumo
    Then el resultado es 3
```

```cpp
#include <cucumber-cpp/autodetect.hpp>

GIVEN("^dos números (\\d+) y (\\d+)$") {
    REGEX_PARAM(int, a);
    REGEX_PARAM(int, b);
    // guardar a y b
}

WHEN("^los sumo$") { /* sumar */ }

THEN("^el resultado es (\\d+)$") {
    REGEX_PARAM(int, esperado);
    // assert
}
```

## Enlaces

- Documentación: https://github.com/cucumber/cucumber-cpp#readme
