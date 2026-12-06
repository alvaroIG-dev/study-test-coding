# testify

**Tipo:** Framework — aserciones / mocks / suites
**Lenguaje:** Go
**Referencia oficial:** [github.com/stretchr/testify](https://github.com/stretchr/testify)

## Qué es

Conjunto de paquetes que complementan a `testing` de Go con **aserciones legibles**, **mocks**, **suites** y helpers. Es la librería de test más usada en Go.

## Características

- `require` (aborta) y `assert` (continúa) con aserciones expresivas.
- Mocks con `mock.Mock`, `On(...).Return(...)` y `AssertExpectations`.
- Suites estilo xUnit con `suite.Suite` y `SetupTest`.
- Tablas con mensajes de error claros.
- Complementa (no reemplaza) al runner `go test`.

## Ejemplo básico

```go
package calculadora

import (
    "testing"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/require"
)

func TestSuma(t *testing.T) {
    got, err := Suma(1, 2)
    require.NoError(t, err)
    assert.Equal(t, 3, got)
}
```

## Enlaces

- Documentación: https://github.com/stretchr/testify#readme
