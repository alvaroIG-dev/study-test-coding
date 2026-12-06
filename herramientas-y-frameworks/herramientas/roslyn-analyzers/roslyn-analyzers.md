# Roslyn analyzers

**Tipo:** Herramienta — análisis estático (compilador Roslyn)
**Lenguaje:** C# (.NET)
**Referencia oficial:** [learn.microsoft.com — Roslyn analyzers](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview)

## Qué es

Analizadores de código que se ejecutan durante la compilación sobre la plataforma **Roslyn**. Detectan problemas de estilo, calidad, seguridad y rendimiento en C# y Visual Basic.

## Características

- Análisis en tiempo de compilación (IDE y build).
- Reglas de estilo, naming, calidad y seguridad.
- `AnalysisLevel` configurable (`.NET analyzers`).
- Correcciones automáticas (code fixes).
- Base de herramientas como StyleCop y los analizadores de .NET.

## Ejemplo básico

```xml
<!-- .editorconfig -->
[*.cs]
dotnet_diagnostic.CA2000.severity = warning
```

```bash
dotnet build -p:TreatWarningsAsErrors=true
```

## Enlaces

- Documentación: https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview
