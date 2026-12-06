# Cypress

**Tipo:** Framework — E2E / component testing
**Lenguaje:** JavaScript / TypeScript
**Referencia oficial:** [cypress.io](https://www.cypress.io/)

## Qué es

Framework de test end-to-end para aplicaciones web que se ejecuta **dentro del navegador**, con un runner visual y una API encadenable para simular interacciones de usuario.

## Características

- Ejecución en el navegador real con depuración visual (time-travel).
- API `cy.get().click().should()` con esperas automáticas.
- Stubbing de red con `cy.intercept()`.
- Dashboard para grabaciones y paralelización en la nube.
- También soporta *component testing* (React, Vue, etc.).

## Ejemplo básico

```js
// cypress/e2e/login.cy.js
describe('Login', () => {
  it('accede con credenciales válidas', () => {
    cy.visit('/login');
    cy.get('input[name="email"]').type('ana@example.com');
    cy.get('input[name="password"]').type('secreto');
    cy.get('button[type="submit"]').click();
    cy.contains('Bienvenida').should('be.visible');
  });
});
```

## Enlaces

- Documentación: https://docs.cypress.io/
