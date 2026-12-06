# Playwright

**Tipo:** Framework — E2E / browser automation
**Lenguaje:** Multi-lenguaje (JavaScript/TypeScript, Python, Java, .NET, Ruby)
**Referencia oficial:** [playwright.dev](https://playwright.dev/)

## Qué es

Framework de automatización de navegadores de Microsoft para tests end-to-end fiables. Controla Chromium, Firefox y WebKit con una única API y auto-espera (auto-wait) para evitar flakiness.

## Características

- Multi-navegador y multi-plataforma.
- Auto-wait y reintentos automáticos de acciones.
- Aislamiento por contexto y trazas/graban vídeo del test.
- Generador de código y inspector de selectores.
- Ejecución paralela y soporte de dispositivos móviles.

## Ejemplo básico

```js
// ejemplo.spec.js
const { test, expect } = require('@playwright/test');

test('la página carga el título', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle(/Example/);
});
```

## Enlaces

- Documentación: https://playwright.dev/docs/intro
