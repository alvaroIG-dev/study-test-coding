# Stryker.NET

**Tipo:** Framework — mutation testing
**Lenguaje:** C# (.NET)
**Referencia oficial:** [stryker-mutator.io — Stryker.NET](https://stryker-mutator.io/docs/stryker-net/introduction/)

## Qué es

Variante de [Stryker](https://stryker-mutator.io/) para .NET. Introduce **mutaciones** en el código y ejecuta tu suite para comprobar cuántos mutantes detecta, midiendo la calidad real de los tests.

## Características

- Mutadores específicos de C# (operadores, LINQ, strings, etc.).
- Informe de *mutation score* con detalle por archivo.
- Integración con xUnit, NUnit y MSTest.
- Reportes HTML y JSON.
- Soporte de proyectos con `dotnet test`.

## Ejemplo básico

```bash
dotnet tool install -g dotnet-stryker
dotnet stryker
# genera informe en StrykerOutput/
```

```json
// stryker-config.json
{
  "stryker-config": {
    "reporters": ["html", "progress"]
  }
}
```

## Enlaces

- Documentación: https://stryker-mutator.io/docs/stryker-net/introduction/
