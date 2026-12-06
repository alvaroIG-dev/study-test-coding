# Go testing (std)

**Tipo:** Framework — unitario (biblioteca estándar)
**Lenguaje:** Go
**Referencia oficial:** [pkg.go.dev/testing](https://pkg.go.dev/testing)

## Qué es

Paquete de test integrado en la biblioteca estándar de Go. Proporciona el runner (`go test`), funciones de test, benchmarks, ejemplos y fuzzing nativo.

## Características

- Funciones `TestXxx(t *testing.T)` y `go test ./...`.
- Subtests con `t.Run` y tests en tabla (table-driven).
- Benchmarks (`BenchmarkXxx`), ejemplos (`ExampleXxx`) y fuzzing (`FuzzXxx`).
- Cobertura integrada con `go test -cover`.
- Sin dependencias externas.

## Ejemplo básico

```go
package calculadora

import "testing"

func TestSuma(t *testing.T) {
    casos := []struct {
        nombre   string
        a, b, r  int
    }{
        {"positivos", 1, 2, 3},
        {"cero", 0, 5, 5},
    }

    for _, c := range casos {
        t.Run(c.nombre, func(t *testing.T) {
            if got := Suma(c.a, c.b); got != c.r {
                t.Errorf("Suma(%d,%d) = %d; se esperaba %d", c.a, c.b, got, c.r)
            }
        })
    }
}
```

## Enlaces

- Documentación: https://pkg.go.dev/testing
