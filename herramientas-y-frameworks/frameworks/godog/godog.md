# Godog

**Tipo:** Framework — BDD
**Lenguaje:** Go
**Referencia oficial:** [github.com/cucumber/godog](https://github.com/cucumber/godog)

## Qué es

Framework de BDD para Go basado en Cucumber. Ejecuta especificaciones **Gherkin** (Given/When/Then) conectadas a *step definitions* en Go, integrado con `go test`.

## Características

- Archivos `.feature` con escenarios y *Scenario Outline*.
- Step definitions con `godog.Step` y expresiones regulares.
- Contexto compartido por escenario.
- Hooks `Before`/`After`.
- Integración con `go test` mediante `TestMain`.

## Ejemplo básico

```gherkin
# features/suma.feature
Feature: Suma
  Scenario: suma básica
    Given dos números 1 y 2
    When los sumo
    Then el resultado es 3
```

```go
package main

import "github.com/cucumber/godog"

func dosNumeros(a, b int) func(ctx *godog.ScenarioContext) {
    return func(ctx *godog.ScenarioContext) {
        // ...
    }
}
```

## Enlaces

- Documentación: https://github.com/cucumber/godog#readme
