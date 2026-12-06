# RapidCheck

**Tipo:** Framework — property-based testing
**Lenguaje:** C++
**Referencia oficial:** [github.com/emil-e/rapidcheck](https://github.com/emil-e/rapidcheck)

## Qué es

Framework de *property-based testing* para C++, inspirado en QuickCheck. Genera entradas aleatorias para tus **propiedades** y reduce automáticamente el contraejemplo.

## Características

- Generadores para tipos comunes y contenedores.
- Shrinking automático del fallo mínimo.
- Macros `rc::check` para definir propiedades.
- Integración con Catch2 y GoogleTest.
- Útil para algoritmos, parsers y estructuras de datos.

## Ejemplo básico

```cpp
#include <rapidcheck.h>

int main() {
    rc::check("revertir dos veces es identidad",
        [](const std::vector<int>& xs) {
            auto r = xs;
            std::reverse(r.begin(), r.end());
            std::reverse(r.begin(), r.end());
            RC_ASSERT(r == xs);
        });
    return 0;
}
```

## Enlaces

- Documentación: https://github.com/emil-e/rapidcheck#readme
