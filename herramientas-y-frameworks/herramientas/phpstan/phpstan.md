# PHPStan

**Tipo:** Herramienta — análisis estático
**Lenguaje:** PHP
**Referencia oficial:** [phpstan.org](https://phpstan.org/)

## Qué es

Analizador estático para PHP que encuentra bugs **sin ejecutar el código**, infiriendo tipos y verificando llamadas, retornos y estructuras de datos.

## Características

- Niveles de análisis (0-9) progresivos.
- Detección de errores de tipos, nulls y llamadas incorrectas.
- Soporte de generics y docblocks (PHPDoc).
- Extensiones para frameworks (Symfony, Laravel, etc.).
- Integración con CI y editores.

## Ejemplo básico

```bash
composer require --dev phpstan/phpstan

vendor/bin/phpstan analyse src --level=8
```

```php
// detecta: método que espera int recibe string
function suma(int $a, int $b): int { return $a + $b; }
suma("1", 2); // error de PHPStan
```

## Enlaces

- Documentación: https://phpstan.org/user-guide/getting-started
