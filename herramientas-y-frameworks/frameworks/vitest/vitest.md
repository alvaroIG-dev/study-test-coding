# Vitest

**Tipo:** Framework — unitario / integración
**Lenguaje:** JavaScript / TypeScript
**Referencia oficial:** [vitest.dev](https://vitest.dev/)

## Qué es

Framework de test ultrarrápido construido sobre **Vite**. API compatible con Jest pero con arranque y HMR nativos, ideal para proyectos modernos de frontend.

## Características

- Configuración nativa con Vite (`vite.config.ts`).
- API similar a Jest (`describe`, `it`, `expect`).
- Ejecución paralela de tests por worker.
- ESM nativo y TypeScript sin configuración extra.
- Modo watch con Hot Module Reloading (HMR).

## Ejemplo básico

```ts
// sum.test.ts
import { describe, it, expect } from 'vitest';

const sum = (a: number, b: number) => a + b;

describe('sum', () => {
  it('suma dos números', () => {
    expect(sum(1, 2)).toBe(3);
  });
});
```

## Enlaces

- Documentación: https://vitest.dev/guide/
