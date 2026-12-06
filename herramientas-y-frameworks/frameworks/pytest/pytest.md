# pytest

**Tipo:** Framework — unitario / integración
**Lenguaje:** Python
**Referencia oficial:** [docs.pytest.org](https://docs.pytest.org/)

## Qué es

El framework de test más popular de Python. Combina una sintaxis mínima basada en `assert` nativo con un potente sistema de **fixtures**, parametrización y un ecosistema enorme de plugins.

## Características

- Tests como funciones `test_*` con `assert` directo.
- Fixtures (`@pytest.fixture`) para preparar y reutilizar estado.
- Parametrización con `@pytest.mark.parametrize`.
- Plugins: `pytest-cov`, `pytest-xdist` (paralelo), `pytest-mock`, etc.
- Reportes detallados de fallos con introspección de valores.

## Ejemplo básico

```python
# test_calculadora.py
import pytest
from calculadora import suma, divide

def test_suma():
    assert suma(1, 2) == 3

@pytest.mark.parametrize("a,b,esperado", [(1, 2, 3), (5, 5, 10), (-1, 1, 0)])
def test_suma_parametrizado(a, b, esperado):
    assert suma(a, b) == esperado

def test_divide_por_cero():
    with pytest.raises(ZeroDivisionError):
        divide(1, 0)
```

## Enlaces

- Documentación: https://docs.pytest.org/en/stable/
