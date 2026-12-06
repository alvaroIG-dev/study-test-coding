# TestNG

**Tipo:** Framework — tests unitarios / integración
**Lenguaje:** Java
**Referencia oficial:** [testng.org](https://testng.org/)

## Qué es

Framework de test para Java inspirado en JUnit y NUnit, pensado para cubrir una gama más amplia de escenarios (unitarios, integración, end-to-end) con una configuración potente basada en XML o anotaciones.

## Características

- Anotaciones ricas: `@Test`, `@BeforeSuite`, `@BeforeClass`, `@DataProvider`, `@Factory`.
- `@DataProvider` para tests guiados por datos (data-driven testing).
- Agrupación, dependencias entre tests y prioridades.
- Ejecución en paralelo y reporting HTML integrado.
- Soporte de `testng.xml` para suites y parámetros.

## Ejemplo básico

```java
import org.testng.annotations.Test;
import static org.testng.Assert.assertEquals;

public class CalculadoraTest {
    @Test(dataProvider = "datos")
    public void suma(int a, int b, int esperado) {
        assertEquals(Calculadora.suma(a, b), esperado);
    }

    @org.testng.annotations.DataProvider
    public Object[][] datos() {
        return new Object[][] { {1, 2, 3}, {5, 5, 10}, {-1, 1, 0} };
    }
}
```

## Enlaces

- Documentación: https://testng.org/documentation
