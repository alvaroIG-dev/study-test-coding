# Testcontainers

**Tipo:** Framework — tests de integración con contenedores
**Lenguaje:** Multi-lenguaje (Java, .NET, Go, Rust, Node.js, Python, Ruby)
**Referencia oficial:** [testcontainers.com](https://testcontainers.com/)

## Qué es

Librería que levanta **contenedores Docker desechables** (bases de datos, colas, navegadores, etc.) desde los tests, permitiendo pruebas de integración reales, reproducibles y aisladas.

## Características

- Arranca contenedores reales (PostgreSQL, Redis, Kafka, Selenium Grid…) en cada suite.
- Módulos preconfigurados por tecnología (p. ej. `testcontainers` de PostgreSQL).
- Ciclo de vida gestionado: crear, iniciar y destruir automáticamente.
- Determinista: mismo entorno en local y en CI.
- Alternativa real a mocks para dependencias de infraestructura.

## Ejemplo básico (Java)

```java
import org.testcontainers.containers.PostgreSQLContainer;
import org.junit.jupiter.api.Test;

class RepositorioTest {
    static PostgreSQLContainer<?> postgres =
        new PostgreSQLContainer<>("postgres:16");

    @Test
    void conectaYConsulta() {
        postgres.start();
        // usar postgres.getJdbcUrl() para conectarse
        // ...
        postgres.stop();
    }
}
```

## Enlaces

- Documentación Java: https://java.testcontainers.org/
- .NET: https://dotnet.testcontainers.org/
- Go: https://golang.testcontainers.org/
