# Ktor test

**Tipo:** Framework — integración (Ktor)
**Lenguaje:** Kotlin
**Referencia oficial:** [ktor.io — Testing](https://ktor.io/docs/testing.html)

## Qué es

Herramientas de test del framework Ktor que permiten probar rutas y aplicaciones HTTP **sin levantar un servidor**, usando un motor de test en memoria.

## Características

- `testApplication { }` para ejecutar la app en memoria.
- Cliente de test (`client.get`, `client.post`) con aserciones.
- Configuración de rutas y plugins para pruebas.
- Soporte de dependencias y entornos aislados.
- Integración con kotlin.test y JUnit.

## Ejemplo básico

```kotlin
import io.ktor.server.testing.*
import kotlin.test.Test
import kotlin.test.assertEquals

class AppTest {
    @Test
    fun saludoRespondeOk() = testApplication {
        application { module() }
        val response = client.get("/saludo")
        assertEquals(200, response.status.value)
    }
}
```

## Enlaces

- Documentación: https://ktor.io/docs/testing.html
