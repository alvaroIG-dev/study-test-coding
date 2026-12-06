# Selenium

**Tipo:** Framework — E2E / browser automation
**Lenguaje:** Multi-lenguaje (Java, Python, C#, JavaScript, Ruby, etc.)
**Referencia oficial:** [selenium.dev](https://www.selenium.dev/)

## Qué es

Conjunto de herramientas para automatizar navegadores web. **Selenium WebDriver** controla un navegador real mediante una API estándar (W3C WebDriver), lo que lo hace independiente de lenguaje y navegador.

## Características

- WebDriver para Chrome, Firefox, Edge, Safari, etc.
- Bindings oficiales para muchos lenguajes.
- Selenium Grid para ejecución distribuida y paralela.
- Componentes complementarios: IDE (grabación) y Selenium Manager.
- Base de muchos frameworks E2E de alto nivel.

## Ejemplo básico (Python)

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://example.com")

titulo = driver.find_element(By.TAG_NAME, "h1").text
assert "Example" in titulo

driver.quit()
```

## Enlaces

- Documentación: https://www.selenium.dev/documentation/
