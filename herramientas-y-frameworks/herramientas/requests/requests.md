# requests

**Tipo:** Herramienta — cliente HTTP (para API testing)
**Lenguaje:** Python
**Referencia oficial:** [requests.readthedocs.io](https://requests.readthedocs.io/)

## Qué es

La librería HTTP de Python más usada. En testing se emplea junto a pytest/unittest para **pruebas de integración y de APIs REST**: hacer peticiones y verificar respuestas.

## Características

- API sencilla: `requests.get`, `post`, `put`, `delete`.
- Sesiones, headers, params, autenticación y cookies.
- Respuestas con `.status_code`, `.json()`, `.text`.
- Redirecciones, timeouts y subida de archivos.
- Base de muchos tests de API en Python.

## Ejemplo básico

```python
import requests
import responses  # mock de HTTP en tests

def test_obtiene_usuario():
    resp = requests.get("https://api.example.com/usuarios/1")
    assert resp.status_code == 200
    assert resp.json()["nombre"] == "Ana"
```

## Enlaces

- Documentación: https://requests.readthedocs.io/en/latest/
