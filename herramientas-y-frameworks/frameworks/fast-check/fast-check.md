# fast-check

**Tipo:** Framework — property-based testing
**Lenguaje:** JavaScript / TypeScript
**Referencia oficial:** [fast-check.dev](https://fast-check.dev/)

## Qué es

Framework de *property-based testing* para JavaScript/TypeScript. Genera miles de entradas aleatorias a partir de las **propiedades** que defines y reduce automáticamente (*shrink*) el contraejemplo mínimo.

## Características

- Generadores (*arbitraries*) para tipos comunes y compuestos.
- Shrinking automático del fallo más pequeño.
- Detección de regresiones mediante *replays* de semillas.
- Integración con Jest, Vitest, Mocha, etc.
- Ideal para serialización, parsers, ordenación y algoritmos.

## Ejemplo básico

```ts
import fc from 'fast-check';

test('revertir dos veces devuelve el original', () => {
  fc.assert(
    fc.property(fc.string(), (s) => {
      expect([...s].reverse().reverse().join('')).toBe(s);
    })
  );
});
```

## Enlaces

- Documentación: https://fast-check.dev/docs/introduction/
