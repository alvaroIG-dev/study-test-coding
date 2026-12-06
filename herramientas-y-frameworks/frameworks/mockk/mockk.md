# MockK

**Tipo:** Framework — mocking (dobles de prueba)
**Lenguaje:** Kotlin
**Referencia oficial:** [mockk.io](https://mockk.io/)

## Qué es

Librería de mocking diseñada específicamente para Kotlin. Aprovecha las capacidades del lenguaje (extensiones, lambdas, coroutines) para crear mocks, stubs y spies idiomáticos.

## Características

- `mockk<Clase>()`, `every { ... } returns ...`, `verify { ... }`.
- Soporte nativo de `suspend` y coroutines (`coEvery`, `coVerify`).
- Mocks de clases finales (sin necesidad de interfaces).
- Spies y relajación de llamadas no configuradas.
- Integración con JUnit 5 y kotlin.test.

## Ejemplo básico

```kotlin
import io.mockk.every
import io.mockk.mockk
import io.mockk.verify
import kotlin.test.Test
import kotlin.test.assertTrue

class PedidoServiceTest {
    private val repo = mockk<Repositorio>()

    @Test
    fun compraConStock() {
        every { repo.tieneStock("A1") } returns true
        val service = PedidoService(repo)

        val ok = service.comprar("A1")

        assertTrue(ok)
        verify(exactly = 1) { repo.tieneStock("A1") }
    }
}
```

## Enlaces

- Documentación: https://mockk.io/
