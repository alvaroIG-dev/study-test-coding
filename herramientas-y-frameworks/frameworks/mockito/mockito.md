# Mockito

**Tipo:** Framework — mocking (dobles de prueba)
**Lenguaje:** Java
**Referencia oficial:** [site.mockito.org](https://site.mockito.org/)

## Qué es

El framework de mocking más usado en Java. Crea **mocks**, **spies** y **stubs** de dependencias para aislar la unidad bajo prueba y verificar interacciones.

## Características

- Creación sencilla: `mock(Clase.class)` o anotación `@Mock`.
- Stubbing con `when(...).thenReturn(...)`.
- Verificación de interacciones con `verify(...)` y matchers (`any()`, `eq()`).
- Soporta mocks parciales (spies) y captura de argumentos (`ArgumentCaptor`).
- Integración con JUnit 5 mediante `MockitoExtension`.

## Ejemplo básico

```java
import static org.mockito.Mockito.*;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

class PedidoServiceTest {
    @Test
    void confirmaPedidoCuandoHayStock() {
        Repositorio repo = mock(Repositorio.class);
        when(repo.tieneStock("A1")).thenReturn(true);

        PedidoService service = new PedidoService(repo);
        boolean resultado = service.comprar("A1");

        assertTrue(resultado);
        verify(repo).tieneStock("A1");
    }
}
```

## Enlaces

- Documentación: https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html
