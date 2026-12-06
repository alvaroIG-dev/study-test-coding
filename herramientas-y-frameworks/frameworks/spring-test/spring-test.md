# Spring Test

**Tipo:** Framework — tests de integración
**Lenguaje:** Java (Spring)
**Referencia oficial:** [docs.spring.io — Testing](https://docs.spring.io/spring-framework/reference/testing.html)

## Qué es

Módulo de testing de Spring Framework que permite levantar el contexto de la aplicación (`ApplicationContext`) en los tests y ejecutar pruebas de integración reales contra beans, bases de datos y MVC.

## Características

- `@SpringBootTest` (Spring Boot) y `@ContextConfiguration` para cargar el contexto.
- `@MockBean` / `@MockitoBean` para reemplazar beans por mocks.
- `@DataJpaTest`, `@WebMvcTest`, `@RestClientTest` para cortes específicos.
- `MockMvc` para probar controladores HTTP sin servidor real.
- `@Transactional` para rollback automático de datos en cada test.

## Ejemplo básico

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

@SpringBootTest
class UsuarioServiceTest {
    @Autowired
    private UsuarioService service;

    @Test
    void encuentraUsuarioExistente() {
        assertTrue(service.existe("admin"));
    }
}
```

## Enlaces

- Documentación: https://docs.spring.io/spring-framework/reference/testing.html
