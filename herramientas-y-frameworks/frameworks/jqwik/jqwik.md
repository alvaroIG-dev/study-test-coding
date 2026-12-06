# jqwik

**Tipo:** Framework — property-based testing
**Lenguaje:** Java (JVM)
**Referencia oficial:** [jqwik.net](https://jqwik.net/)

## Qué es

Framework de *property-based testing* para la JVM. En lugar de ejemplos concretos, escribes **propiedades** que se verifican contra cientos de entradas generadas automáticamente, con **shrinking** automático del contraejemplo mínimo.

## Características

- Generadores integrados (`@ForAll` con tipos, rangos, colecciones).
- Shrinking automático para reducir el fallo al caso más pequeño.
- Soporte de *assumptions* y generadores personalizados.
- Se integra con JUnit 5 (es un motor de test propio).
- Útil para algoritmos, serialización, parsers y edge cases.

## Ejemplo básico

```java
import net.jqwik.api.*;

class PropiedadesTest {
    @Property
    boolean reversaEsInvolutiva(@ForAll String s) {
        // invertir dos veces devuelve la cadena original
        return new StringBuilder(s).reverse().reverse().toString().equals(s);
    }

    @Property
    boolean sumaEsConmutativa(@ForAll int a, @ForAll int b) {
        return (a + b) == (b + a);
    }
}
```

## Enlaces

- Documentación: https://jqwik.net/docs/current/user-guide.html
