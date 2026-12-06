# Testing Library

**Tipo:** Framework — tests de componente / UI
**Lenguaje:** JavaScript / TypeScript
**Referencia oficial:** [testing-library.com](https://testing-library.com/)

## Qué es

Familia de utilidades para testear UI **desde la perspectiva del usuario**: consultas por rol, texto o accesibilidad, no por implementación. Incluye React Testing Library, DOM Testing Library, etc.

## Características

- Consultas accesibles: `getByRole`, `getByLabelText`, `getByText`.
- Fomenta testear comportamiento, no detalles internos.
- Funciona con Jest, Vitest o cualquier runner.
- Variantes para React, Vue, Svelte, Angular, etc.
- Promueve buenas prácticas de accesibilidad.

## Ejemplo básico

```jsx
import { render, screen, fireEvent } from '@testing-library/react';
import Contador from './Contador';

test('incrementa el contador', () => {
  render(<Contador />);
  fireEvent.click(screen.getByRole('button', { name: /incrementar/i }));
  expect(screen.getByText('1')).toBeInTheDocument();
});
```

## Enlaces

- Documentación: https://testing-library.com/docs/
