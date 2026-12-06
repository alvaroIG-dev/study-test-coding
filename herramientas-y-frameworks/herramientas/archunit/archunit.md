# ArchUnit

**Tipo:** Herramienta — test de arquitectura
**Lenguaje:** Java
**Referencia oficial:** [archunit.org](https://www.archunit.org/)

## Qué es

Librería de Java para verificar la **arquitectura** de tu código mediante tests. Define reglas (dependencias entre capas, naming, ciclos) y las comprueba automáticamente.

## Características

- Reglas de arquitectura como tests JUnit.
- Verifica dependencias entre paquetes/clases (`layeredArchitecture`).
- Reglas de naming y de paquetes.
- Detección de dependencias cíclicas.
- Protege la arquitectura frente a regresiones.

## Ejemplo básico

```java
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;
import static com.tngtech.archunit.library.Architectures.layeredArchitecture;

@AnalyzeClasses(packages = "com.miapp")
public class ArquitecturaTest {

    @ArchTest
    static final ArchRule capas = layeredArchitecture()
        .layer("Controller").definedBy("..controller..")
        .layer("Service").definedBy("..service..")
        .layer("Repository").definedBy("..repository..")
        .whereLayer("Controller").mayNotBeAccessedByAnyLayer()
        .whereLayer("Service").mayOnlyBeAccessedByLayers("Controller");
}
```

## Enlaces

- Documentación: https://www.archunit.org/userguide/html/000_Index.html
