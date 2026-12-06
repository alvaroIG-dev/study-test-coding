# Mocha

**Tipo:** Framework — unitario / integración (runner + estructura)
**Lenguaje:** JavaScript / TypeScript
**Referencia oficial:** [mochajs.org](https://mochajs.org/)

## Qué es

Framework de test para Node.js y navegador, flexible y extensible. Proporciona el runner y la estructura (`describe`/`it`) y deja las aserciones a librerías como **Chai** o **node:assert**.

## Características

- API `describe`/`it` con hooks `before`, `after`, `beforeEach`, `afterEach`.
- Altamente configurable (reporters, timeouts, parallel mode).
- Soporte de async/await, promesas y callbacks.
- Combinable con cualquier librería de aserciones y mocks (Sinon).

## Ejemplo básico

```js
const assert = require('node:assert');
const { sum } = require('./sum');

describe('sum', () => {
  it('suma dos números', () => {
    assert.strictEqual(sum(1, 2), 3);
  });
});
```

## Enlaces

- Documentación: https://mochajs.org/
