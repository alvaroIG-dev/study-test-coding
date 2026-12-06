# REST Assured

**Tipo:** Framework — API testing (REST)
**Lenguaje:** Java
**Referencia oficial:** [rest-assured.io](https://rest-assured.io/)

## Qué es

DSL de Java para probar servicios REST/HTTP. Permite escribir tests de API legibles, encadenando petición → validación, e integra validación de JSON/XML, autenticación y esquemas.

## Características

- Sintaxis fluida: `given().when().then()`.
- Validación de cuerpo JSON con JsonPath, Hamcrest o XmlPath.
- Soporte de autenticación (basic, OAuth), headers, parámetros y cookies.
- Integración con JUnit/TestNG y Spring Boot Test.
- Validación de esquemas JSON Schema.

## Ejemplo básico

```java
import static io.restassured.RestAssured.*;
import static org.hamcrest.Matchers.*;

public class ApiTest {
    @org.junit.jupiter.api.Test
    void obtieneUsuario() {
        given()
            .baseUri("https://api.example.com")
            .header("Accept", "application/json")
        .when()
            .get("/usuarios/1")
        .then()
            .statusCode(200)
            .body("nombre", equalTo("Ana"));
    }
}
```

## Enlaces

- Documentación: https://github.com/rest-assured/rest-assured/wiki/Usage
