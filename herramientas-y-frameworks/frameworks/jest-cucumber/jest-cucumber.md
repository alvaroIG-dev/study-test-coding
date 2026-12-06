# Jest-Cucumber

**Tipo:** Framework — BDD (sobre Jest)
**Lenguaje:** JavaScript / TypeScript
**Referencia oficial:** [github.com/bencompton/jest-cucumber](https://github.com/bencompton/jest-cucumber)

## Qué es

Librería que integra escenarios **Gherkin** con Jest, permitiendo escribir tests BDD dentro del runner de Jest sin depender del runner de Cucumber.

## Características

- Escribe escenarios Gherkin directamente en archivos `.test.js`.
- Mapea pasos a funciones con `given`/`when`/`then`.
- Usa el matcher y el reporte de Jest.
- Útil cuando el proyecto ya está estandarizado en Jest.
- Soporta *Scenario Outline* con tablas.

## Ejemplo básico

```js
const { loadFeature, defineFeature } = require('jest-cucumber');
const { sum } = require('./sum');

const feature = loadFeature('./features/suma.feature');

defineFeature(feature, (test) => {
  test('suma básica', ({ given, when, then }) => {
    let a, b, r;
    given('dos números 1 y 2', () => { a = 1; b = 2; });
    when('los sumo', () => { r = sum(a, b); });
    then('el resultado es 3', () => { expect(r).toBe(3); });
  });
});
```

## Enlaces

- Documentación: https://github.com/bencompton/jest-cucumber#readme
