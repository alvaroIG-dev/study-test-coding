# Kotest

**Tipo:** Framework — unitario / property-based / BDD
**Lenguaje:** Kotlin
**Referencia oficial:** [kotest.io](https://kotest.io/)

## Qué es

Framework de test flexible y potente para Kotlin. Ofrece múltiples estilos (describe/it, should, string), property-based testing y matchers extensibles.

## Características

- Múltiples estilos de test (FunSpec, DescribeSpec, ShouldSpec, StringSpec).
- Property-based testing integrado (`forAll`, `checkAll`).
- Matchers ricos (`shouldBe`, `shouldContain`, etc.).
- Soporte de coroutines y tests en tiempo real.
- Integración con JUnit 5 y kotlin.test.

## Ejemplo básico

```kotlin
import io.kotest.core.spec.style.StringSpec
import io.kotest.matchers.shouldBe

class CalculadoraSpec : StringSpec({
    "suma dos números" {
        suma(1, 2) shouldBe 3
    }

    "suma es conmutativa" {
        forAll<Int, Int> { a, b ->
            suma(a, b) == suma(b, a)
        }
    }
})
```

## Enlaces

- Documentación: https://kotest.io/docs/
