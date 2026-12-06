# mypy

**Tipo:** Herramienta — chequeo de tipos (análisis estático)
**Lenguaje:** Python
**Referencia oficial:** [mypy-lang.org](https://mypy-lang.org/)

## Qué es

Comprobador de tipos estático para Python. Analiza las anotaciones de tipo (`def f(x: int) -> int`) **sin ejecutar el código** y detecta errores de tipos antes del runtime.

## Características

- Verifica anotaciones de tipo de forma estática.
- Detecta errores de tipos y `None` inesperados.
- Configurable con `mypy.ini` o `pyproject.toml`.
- Integración con IDEs y pre-commit.
- Complementa (no sustituye) al testing dinámico.

## Ejemplo básico

```python
def saludo(nombre: str) -> str:
    return "Hola " + nombre

saludo(123)  # error: Argument 1 has incompatible type "int"
```

```bash
pip install mypy
mypy src/
```

## Enlaces

- Documentación: https://mypy.readthedocs.io/
