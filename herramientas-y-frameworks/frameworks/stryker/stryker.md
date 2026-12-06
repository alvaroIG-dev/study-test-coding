# Stryker

**Tipo:** Framework — mutation testing
**Lenguaje:** JavaScript / TypeScript (también .NET, Scala)
**Referencia oficial:** [stryker-mutator.io](https://stryker-mutator.io/)

## Qué es

Framework de *mutation testing* para JavaScript/TypeScript. Genera **mutantes** del código y verifica si tu suite los detecta, evaluando así la efectividad real de los tests.

## Características

- Mutadores para operadores, literales, condiciones, etc.
- Informe de *mutation score* con detalle por archivo.
- Integración con Jest, Mocha, Vitest y Karma.
- Reportes HTML y soporte de *incremental* para proyectos grandes.
- API de plugins para extender mutadores.

## Ejemplo básico

```bash
# instalar y ejecutar
npm install --save-dev @stryker-mutator/core
npx stryker run
```

```js
// stryker.config.js
export default {
  testRunner: 'vitest',
  reporters: ['html', 'clear-text', 'progress'],
  coverageAnalysis: 'perTest',
};
```

## Enlaces

- Documentación: https://stryker-mutator.io/docs/stryker-js/introduction/
