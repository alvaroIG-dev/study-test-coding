# Hypothesis

**Tipo:** Framework — property-based testing
**Lenguaje:** Python
**Referencia oficial:** [hypothesis.readthedocs.io](https://hypothesis.readthedocs.io/)

## Qué es

Librería de *property-based testing* para Python. Define **propiedades** que se comprueban con datos generados automáticamente, buscando contraejemplos y reduciéndolos (*shrinking*) al mínimo.

## Características

- Estrategias (`strategies`) para generar datos: enteros, listas, texto, dicts, etc.
- Shrinking automático del contraejemplo más simple.
- Base de datos de ejemplos fallidos para reproducibilidad.
- Integración con pytest (`@given`).
- Soporta hipótesis complejas y generación guiada.

## Ejemplo básico

```python
from hypothesis import given, strategies as st

@given(st.lists(st.integers()))
def test_revertir_dos_veces(xs):
    # revertir una lista dos veces devuelve la original
    assert list(reversed(list(reversed(xs)))) == xs

@given(st.integers(), st.integers())
def test_suma_conmutativa(a, b):
    assert a + b == b + a
```

## Enlaces

- Documentación: https://hypothesis.readthedocs.io/en/latest/
