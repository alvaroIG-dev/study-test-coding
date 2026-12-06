# JUnit 5

**Tipo:** Framework — tests unitarios
**Lenguaje:** Java (y cualquier lenguaje JVM, p. ej. Kotlin)
**Referencia oficial:** [junit.org/junit5](https://junit.org/junit5/)

## Qué es

La quinta generación del framework de test de referencia en la JVM. Aporta una arquitectura modular (JUnit Platform + Jupiter + Vintage) y una API moderna de aserciones, extensiones y ejecución.

## Características

- Anotaciones `@Test`, `@BeforeEach`, `@AfterEach`, `@ParameterizedTest`, `@RepeatedTest`.
- Aserciones con mensajes legibles (`assertEquals`, `assertThrows`, `assertAll`).
- Modelo de extensiones (`@ExtendWith`) para ciclo de vida, mocks e inyección.
- Test parametrizados y test dinámicos (`@TestFactory`).
- Integración total con Maven, Gradle e IDEs.

## Ejemplo básico

```java
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class CalculadoraTest {
    @Test
    void sumaDosNumeros() {
        assertEquals(3, Calculadora.suma(1, 2));
    }

    @Test
    void divisionPorCeroLanzaExcepcion() {
        assertThrows(ArithmeticException.class,
            () -> Calculadora.divide(1, 0));
    }
}
```

## Enlaces

- Documentación: https://junit.org/junit5/docs/current/user-guide/
