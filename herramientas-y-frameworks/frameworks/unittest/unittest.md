# unittest

**Tipo:** Framework — unitario
**Lenguaje:** Python
**Referencia oficial:** [docs.python.org — unittest](https://docs.python.org/3/library/unittest.html)

## Qué es

Framework de test incluido en la **biblioteca estándar** de Python, inspirado en JUnit. No requiere dependencias externas y está disponible en cualquier instalación de Python.

## Características

- Clases de test heredando de `unittest.TestCase`.
- Métodos `assertEqual`, `assertRaises`, `assertTrue`, etc.
- `setUp`/`tearDown` para preparar y limpiar estado.
- Descubrimiento automático de tests con `python -m unittest`.
- Integración con runners y CI sin configuración.

## Ejemplo básico

```python
import unittest
from calculadora import suma, divide

class TestCalculadora(unittest.TestCase):
    def setUp(self):
        self.resultado = None

    def test_suma(self):
        self.assertEqual(suma(1, 2), 3)

    def test_divide_por_cero(self):
        with self.assertRaises(ZeroDivisionError):
            divide(1, 0)

if __name__ == "__main__":
    unittest.main()
```

## Enlaces

- Documentación: https://docs.python.org/3/library/unittest.html
