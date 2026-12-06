# detekt

**Tipo:** Herramienta — linter (análisis estático)
**Lenguaje:** Kotlin
**Referencia oficial:** [detekt.dev](https://detekt.dev/)

## Qué es

Analizador estático para Kotlin. Detecta olores de código, complejidad, estilo y problemas potenciales, con un conjunto de reglas extensible.

## Características

- Reglas de estilo, complejidad, excepciones y más.
- Informes de deuda técnica y métricas.
- Correcciones automáticas con `--auto-correct`.
- Configuración en `detekt.yml`.
- Integración con Gradle, Maven y CI.

## Ejemplo básico

```kotlin
// build.gradle.kts (plugin de detekt)
plugins {
    id("io.gitlab.arturbosch.detekt") version "1.23.7"
}
```

```bash
./gradlew detekt          # analiza
./gradlew detektBaseline  # genera baseline
```

## Enlaces

- Documentación: https://detekt.dev/docs/intro/
