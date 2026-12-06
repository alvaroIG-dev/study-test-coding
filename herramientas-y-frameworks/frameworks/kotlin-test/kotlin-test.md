# kotlin.test

**Tipo:** Framework — unitario (biblioteca estándar)
**Lenguaje:** Kotlin
**Referencia oficial:** [kotlinlang.org — kotlin.test](https://kotlinlang.org/api/latest/kotlin.test/)

## Qué es

Librería de test multiplataforma de Kotlin. Proporciona anotaciones (`@Test`) y aserciones que funcionan igual en JVM, JS y Native, delegando la ejecución en un runner (JUnit, TestNG, etc.).

## Características

- `@Test`, `@Ignore`, `@BeforeTest`, `@AfterTest`.
- Funciones de aserción `assertEquals`, `assertTrue`, `assertFailsWith`.
- Multiplataforma (JVM, JS, Native).
- Se integra con JUnit 5 como backend en JVM.
- Base del testing Kotlin idiomático.

## Ejemplo básico

```kotlin
import kotlin.test.Test
import kotlin.test.assertEquals

class CalculadoraTest {
    @Test
    fun sumaDosNumeros() {
        assertEquals(3, suma(1, 2))
    }
}
```

## Enlaces

- Documentación: https://kotlinlang.org/api/latest/kotlin.test/
