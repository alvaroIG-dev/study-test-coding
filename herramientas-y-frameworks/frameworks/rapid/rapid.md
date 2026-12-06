# Rapid

**Tipo:** Framework — property-based testing
**Lenguaje:** Go
**Referencia oficial:** [github.com/flyingmutant/rapid](https://github.com/flyingmutant/rapid)

## Qué es

Framework moderno de *property-based testing* para Go. Genera datos aleatorios a partir de las **propiedades** que defines, con *shrinking* automático para encontrar el contraejemplo mínimo.

## Características

- Generadores (`rapid.Int()`, `rapid.String()`, `rapid.SliceOf(...)`).
- Shrinking automático del fallo más simple.
- API con `rapid.Check` y pruebas basadas en tablas.
- Integración con `go test`.
- Útil para algoritmos, parsers y estructuras de datos.

## Ejemplo básico

```go
package calculadora

import (
    "testing"
    "pgregory.net/rapid"
)

func TestSumaConmutativa(t *testing.T) {
    rapid.Check(t, func(t *rapid.T) {
        a := rapid.Int().Draw(t, "a").(int)
        b := rapid.Int().Draw(t, "b").(int)
        if Suma(a, b) != Suma(b, a) {
            t.Fatalf("no conmutativa para %d, %d", a, b)
        }
    })
}
```

## Enlaces

- Documentación: https://github.com/flyingmutant/rapid#readme
