# Psalm

**Tipo:** Herramienta — análisis estático
**Lenguaje:** PHP
**Referencia oficial:** [psalm.dev](https://psalm.dev/)

## Qué es

Analizador estático de tipos para PHP, centrado en seguridad de tipos y detección de errores. Proporciona niveles de rigor configurables y es popular en proyectos grandes.

## Características

- Inferencia y verificación de tipos.
- Detección de *taint* (seguridad) y dead code.
- Niveles de rigor (1-8).
- Soporte de generics, enums y atributos.
- IDE (LSP) y CI, con plugins para frameworks.

## Ejemplo básico

```bash
composer require --dev vimeo/psalm

vendor/bin/psalm --init
vendor/bin/psalm
```

## Enlaces

- Documentación: https://psalm.dev/docs/
