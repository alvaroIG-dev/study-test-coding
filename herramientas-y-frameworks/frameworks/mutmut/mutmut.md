# mutmut

**Tipo:** Framework — mutation testing
**Lenguaje:** Python
**Referencia oficial:** [github.com/boxed/mutmut](https://github.com/boxed/mutmut)

## Qué es

Herramienta de *mutation testing* para Python. Introduce mutaciones en el código (cambiar operadores, negar condiciones, modificar valores) y ejecuta tu suite para comprobar cuántos mutantes detecta.

## Características

- Genera mutantes y ejecuta pytest/unittest sobre ellos.
- Informe HTML con el detalle de supervivientes.
- Comandos `mutmut run`, `mutmut show`, `mutmut html`.
- Configurable vía `pyproject.toml` o `setup.cfg`.
- Útil para medir la calidad real de la cobertura.

## Ejemplo básico

```bash
pip install mutmut
mutmut run            # ejecuta la suite contra los mutantes
mutmut html           # genera el informe HTML
mutmut show 12        # muestra el mutante con id 12
```

## Enlaces

- Documentación: https://github.com/boxed/mutmut#readme
