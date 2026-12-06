# Infection

**Tipo:** Framework — mutation testing
**Lenguaje:** PHP
**Referencia oficial:** [infection.github.io](https://infection.github.io/)

## Qué es

Framework de *mutation testing* para PHP. Introduce **mutaciones** en el código y ejecuta PHPUnit/Pest para comprobar cuántos mutantes detecta la suite, midiendo su calidad real.

## Características

- Mutadores para operadores, condicionales, return values, etc.
- Informe de *MSI* (Mutation Score Indicator).
- Configuración por archivo o directorio.
- Integración con PHPUnit y Pest.
- Reportes de texto, JSON y HTML.

## Ejemplo básico

```bash
# instalar
composer require --dev infection/infection

# ejecutar
vendor/bin/infection

# limitar a un directorio
vendor/bin/infection --filter=src
```

## Enlaces

- Documentación: https://infection.github.io/guide/
