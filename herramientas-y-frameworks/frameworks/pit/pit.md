# PIT (Pitest)

**Tipo:** Framework — mutation testing
**Lenguaje:** Java
**Referencia oficial:** [pitest.org](https://pitest.org/)

## Qué es

Herramienta de *mutation testing* para Java. Introduce **mutaciones** en el código (cambiar `>` por `>=`, negar condiciones, sustituir valores) y comprueba si tu suite de tests las detecta, midiendo la calidad real de la suite.

## Características

- Operadores de mutación estándar (condicionales, aritméticos, return values).
- Informe de *mutation score* y de "mutantes supervivientes".
- Integración con Maven, Gradle y Ant.
- Rápido gracias a bytecode manipulado en memoria.
- Detecta tests que pasan sin verificar nada útil.

## Ejemplo básico

```xml
<!-- pom.xml: plugin de PIT -->
<plugin>
  <groupId>org.pitest</groupId>
  <artifactId>pitest-maven</artifactId>
  <version>1.15.0</version>
</plugin>
```

```bash
mvn org.pitest:pitest-maven:mutationCoverage
# genera informe en target/pit-reports
```

## Enlaces

- Documentación: https://pitest.org/quickstart/
