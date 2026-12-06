# Cucumber-JVM

**Tipo:** Framework — BDD
**Lenguaje:** Java / Kotlin / Scala (JVM)
**Referencia oficial:** [cucumber.io — Java](https://cucumber.io/docs/installation/java/)

## Qué es

Implementación para la JVM de [Cucumber](https://cucumber.io/), que ejecuta especificaciones escritas en **Gherkin** (Given/When/Then) y las conecta con código Java mediante *step definitions*.

## Características

- Escenarios legibles por negocio en archivos `.feature`.
- Vincular pasos a código con expresiones regulares o anotaciones `@Given/@When/@Then`.
- Tablas de ejemplos y *Scenario Outline* para data-driven.
- Integración con JUnit 5 y TestNG.
- Reportes HTML/JSON y soporte de `@Tags` para filtrado.

## Ejemplo básico

```gherkin
# calculadora.feature
Feature: Sumar
  Scenario: Suma de dos números
    Given dos números 1 y 2
    When los sumo
    Then el resultado es 3
```

```java
import io.cucumber.java.es.*;

public class StepDefinitions {
    int a, b, r;

    @Dado("dos números {int} y {int}")
    public void numeros(int x, int y) { a = x; b = y; }

    @Cuando("los sumo")
    public void sumo() { r = a + b; }

    @Entonces("el resultado es {int}")
    public void resultado(int esperado) {
        org.junit.jupiter.api.Assertions.assertEquals(esperado, r);
    }
}
```

## Enlaces

- Documentación: https://cucumber.io/docs/installation/java/
