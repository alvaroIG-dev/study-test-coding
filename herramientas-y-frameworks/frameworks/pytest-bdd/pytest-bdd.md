# pytest-bdd

**Tipo:** Framework — BDD (sobre pytest)
**Lenguaje:** Python
**Referencia oficial:** [pypi.org/project/pytest-bdd](https://pypi.org/project/pytest-bdd/)

## Qué es

Plugin de pytest que añade soporte BDD con escenarios **Gherkin**, integrando los pasos como tests nativos de pytest y aprovechando fixtures, parametrización y reportes de pytest.

## Características

- Escenarios `.feature` vinculados a funciones Python.
- Decoradores `@given`, `@when`, `@then` y `@scenario`.
- Uso directo de fixtures y `pytest.mark.parametrize`.
- *Scenario Outline* con tablas de ejemplos.
- Todo el ecosistema de plugins de pytest disponible.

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
# test_suma.py
from pytest_bdd import scenario, given, when, then

@scenario('features/suma.feature', 'suma básica')
def test_suma():
    pass

@given('dos números 1 y 2')
def dos_numeros():
    return {'a': 1, 'b': 2}

@when('los sumo')
def sumo(dos_numeros):
    dos_numeros['r'] = dos_numeros['a'] + dos_numeros['b']

@then('el resultado es 3')
def resultado(dos_numeros):
    assert dos_numeros['r'] == 3
```

## Enlaces

- Documentación: https://pytest-bdd.readthedocs.io/
