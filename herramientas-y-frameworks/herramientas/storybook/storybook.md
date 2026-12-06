# Storybook

**Tipo:** Herramienta — UI (componentes aislados)
**Lenguaje:** JavaScript / TypeScript
**Referencia oficial:** [storybook.js.org](https://storybook.js.org/)

## Qué es

Herramienta para desarrollar y documentar componentes de UI de forma aislada. Cada componente se muestra en "historias" que también sirven para tests visuales, de interacción y de accesibilidad.

## Características

- Historias por componente, editables en vivo.
- Soporta React, Vue, Angular, Svelte y más.
- Addons: Controls, Actions, A11y, viewports.
- Tests de interacción (`@storybook/test`) y visuales (Chromatic).
- Integración con diseño (Figma) y CI.

## Ejemplo básico

```jsx
// Button.stories.jsx
export default { title: 'Button', component: Button };

export const Primary = {
  args: { label: 'Entrar', primary: true },
};

export const Secondary = {
  args: { label: 'Cancelar', primary: false },
};
```

## Enlaces

- Documentación: https://storybook.js.org/docs/
