# Ruff

**Tipo:** Herramienta — linter y formateador (análisis estático)
**Lenguaje:** Python
**Referencia oficial:** [docs.astral.sh/ruff](https://docs.astral.sh/ruff/)

## Qué es

Linter y formateador ultrarrápido para Python, escrito en Rust. Unifica la funcionalidad de herramientas como Flake8, isort y pyupgrade en un solo binario.

## Características

- Linting de cientos de reglas (E, F, I, UP, etc.).
- Formateo de código (`ruff format`) estilo Black.
- Ordenación de imports (`ruff check --fix`).
- Muy rápido (escrito en Rust).
- Configuración en `pyproject.toml`.

## Ejemplo básico

```bash
pip install ruff
ruff check .           # linting
ruff check . --fix     # corregir automáticamente
ruff format .          # formatear
```

```toml
# pyproject.toml
[tool.ruff]
line-length = 100
```

## Enlaces

- Documentación: https://docs.astral.sh/ruff/
