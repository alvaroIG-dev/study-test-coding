# ESLint

**Tipo:** Herramienta — linter (análisis estático)
**Lenguaje:** JavaScript / TypeScript
**Referencia oficial:** [eslint.org](https://eslint.org/)

## Qué es

El linter más usado de JavaScript. Analiza el código **sin ejecutarlo**, detecta errores, malas prácticas y problemas de estilo, y permite corregir muchos de forma automática.

## Características

- Reglas configurables (sintaxis, estilo, buenas prácticas).
- Sistema de plugins y presets (airbnb, standard, etc.).
- Corrección automática con `eslint --fix`.
- Soporte de TypeScript con `@typescript-eslint`.
- Formato de configuración plano (`eslint.config.js`).

## Ejemplo básico

```bash
npm install --save-dev eslint
npx eslint src/          # analiza
npx eslint src/ --fix    # corrige
```

```js
// eslint.config.js
import js from '@eslint/js';

export default [
  js.configs.recommended,
  { rules: { 'no-unused-vars': 'warn', 'eqeqeq': 'error' } },
];
```

## Enlaces

- Documentación: https://eslint.org/docs/latest/
