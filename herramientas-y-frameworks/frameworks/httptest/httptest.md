# httptest

**Tipo:** Framework — API/integración HTTP (biblioteca estándar)
**Lenguaje:** Go
**Referencia oficial:** [pkg.go.dev/net/http/httptest](https://pkg.go.dev/net/http/httptest)

## Qué es

Paquete de la biblioteca estándar de Go para probar manejadores HTTP. Permite ejecutar `http.Handler` con peticiones simuladas y verificar respuestas sin levantar un servidor real.

## Características

- `httptest.NewRecorder` para capturar la respuesta.
- `httptest.NewRequest` para crear peticiones.
- `httptest.NewServer` para servidores de prueba reales.
- Verificación de status, headers y cuerpo.
- Base para tests de routers y APIs REST en Go.

## Ejemplo básico

```go
package main

import (
    "net/http"
    "net/http/httptest"
    "testing"
)

func TestSaludo(t *testing.T) {
    req := httptest.NewRequest("GET", "/saludo", nil)
    rec := httptest.NewRecorder()

    handler(rec, req) // tu http.HandlerFunc

    if rec.Code != http.StatusOK {
        t.Fatalf("código = %d; se esperaba 200", rec.Code)
    }
    if rec.Body.String() != "hola" {
        t.Errorf("cuerpo = %q; se esperaba %q", rec.Body.String(), "hola")
    }
}
```

## Enlaces

- Documentación: https://pkg.go.dev/net/http/httptest
