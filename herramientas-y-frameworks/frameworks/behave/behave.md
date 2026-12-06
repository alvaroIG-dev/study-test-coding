# Behave

**Tipo:** Framework — BDD
**Lenguaje:** Python
**Referencia oficial:** [behave.readthedocs.io](https://behave.readthedocs.io/)

## Qué es

Framework de BDD para Python que ejecuta especificaciones **Gherkin** (Given/When/Then) conectadas a *step definitions* en Python. Sigue la filosofía de Cucumber.

## Características

- Archivos `.feature` con escenarios y *Scenario Outline*.
- Step definitions con decoradores `@given`, `@when`, `@then`.
- Contexto compartido por escenario (`context`).
- Hooks `before_scenario`, `after_step`, etc.
- Reportes y soporte de tags para filtrado.

## Ejemplo básico

```gherkin
# features/suma.feature
Feature: Suma
  Scenario: suma básica
    Given dos números 1 y 2
    When los sumo
    Then el resultado es 3
```

```python
# features/steps/pasos.py
from behave import given, when, then

@given('dos números {a:d} y {b:d}')
def step_dos_numeros(context, a, b):
    context.a, context.b = a, b

@when('los sumo')
def step_sumo(context):
    context.resultado = context.a + context.b

@then('el resultado es {esperado:d}')
def step_resultado(context, esperado):
    assert context.resultado == esperado
```

## Enlaces

- Documentación: https://behave.readthedocs.io/en/stable/
