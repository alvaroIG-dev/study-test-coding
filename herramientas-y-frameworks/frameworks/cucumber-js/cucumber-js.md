# Cucumber.js

**Tipo:** Framework — BDD
**Lenguaje:** JavaScript / TypeScript
**Referencia oficial:** [github.com/cucumber/cucumber-js](https://github.com/cucumber/cucumber-js)

## Qué es

Implementación de [Cucumber](https://cucumber.io/) para JavaScript/Node.js. Ejecuta especificaciones **Gherkin** (Given/When/Then) conectadas a *step definitions* en JavaScript/TypeScript.

## Características

- Archivos `.feature` con escenarios legibles por negocio.
- Step definitions con expresiones (`Given('...', fn)`).
- *Scenario Outline* con tablas de ejemplos.
- Hooks (`Before`, `After`) y *World* compartido.
- Reportes HTML/JSON y perfiles de ejecución.

## Ejemplo básico

```gherkin
# features/suma.feature
Feature: Suma
  Scenario: suma básica
    Given dos números 1 y 2
    When los sumo
    Then el resultado es 3
```

```js
const { Given, When, Then } = require('@cucumber/cucumber');
const assert = require('node:assert');
let a, b, r;

Given('dos números {int} y {int}', (x, y) => { a = x; b = y; });
When('los sumo', () => { r = a + b; });
Then('el resultado es {int}', (esperado) => assert.strictEqual(r, esperado));
```

## Enlaces

- Documentación: https://github.com/cucumber/cucumber-js#readme
