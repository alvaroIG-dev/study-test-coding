# Supertest

**Tipo:** Framework — API testing (HTTP)
**Lenguaje:** JavaScript / TypeScript (Node.js)
**Referencia oficial:** [github.com/ladjs/supertest](https://github.com/ladjs/supertest)

## Qué es

Librería que permite probar servidores HTTP (Express, Koa, etc.) sin levantar un puerto real: envuelve la app y expone una API fluida para hacer peticiones y verificar respuestas.

## Características

- Prueba apps HTTP directamente en memoria (`request(app)`).
- Encadena método, headers, cuerpo y aserciones de respuesta.
- Integración natural con Jest, Mocha o Vitest.
- Verifica status, headers y cuerpo JSON.
- Útil para tests de integración de APIs REST.

## Ejemplo básico

```js
const request = require('supertest');
const app = require('./app'); // Express app

test('GET /usuarios/1 devuelve 200', async () => {
  const res = await request(app)
    .get('/usuarios/1')
    .expect('Content-Type', /json/)
    .expect(200);
  expect(res.body.nombre).toBe('Ana');
});
```

## Enlaces

- Documentación: https://github.com/ladjs/supertest#readme
