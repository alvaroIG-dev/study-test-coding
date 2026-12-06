# Jest

**Tipo:** Framework — unitario / integración / snapshot
**Lenguaje:** JavaScript / TypeScript
**Referencia oficial:** [jestjs.io](https://jestjs.io/)

## Qué es

Framework de testing todo-en-uno de Meta para JavaScript/TypeScript: runner, aserciones, mocks, cobertura y snapshot testing con configuración mínima.

## Características

- Configuración cero en la mayoría de proyectos.
- Mocks y spies integrados (`jest.fn()`, `jest.mock()`, `jest.spyOn()`).
- Snapshot testing para UI y salidas estables.
- Cobertura de código incluida.
- Modo watch y ejecución paralela por defecto.

## Ejemplo básico

```js
// sum.js
export const sum = (a, b) => a + b;

// sum.test.js
import { sum } from './sum';

test('suma dos números', () => {
  expect(sum(1, 2)).toBe(3);
});

test('lanza con cadenas', () => {
  expect(() => sum('a', 2)).toThrow();
});
```

## Enlaces

- Documentación: https://jestjs.io/docs/getting-started
