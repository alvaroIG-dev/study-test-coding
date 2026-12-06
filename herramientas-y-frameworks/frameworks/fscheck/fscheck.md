# FsCheck

**Tipo:** Framework — property-based testing
**Lenguaje:** C# / F# (.NET)
**Referencia oficial:** [fscheck.github.io/FsCheck](https://fscheck.github.io/FsCheck/)

## Qué es

Framework de *property-based testing* para .NET, originado en F# (puerto de QuickCheck). Permite verificar **propiedades** con datos generados aleatoriamente y reduce automáticamente el contraejemplo.

## Características

- Generadores automáticos para tipos comunes y personalizados.
- Shrinking automático del caso mínimo.
- Soporte de ambas sintaxis: F# y C#.
- Integración con xUnit, NUnit y MSTest.
- Ideal para algoritmos, estructuras de datos y serialización.

## Ejemplo básico (C#)

```csharp
using FsCheck;
using FsCheck.Xunit;

public class Propiedades
{
    [Property]
    public bool RevertirDosVeces_EsIdentidad(int[] xs)
    {
        var r = xs.Reverse().Reverse().ToArray();
        return r.SequenceEqual(xs);
    }

    [Property]
    public bool Suma_EsConmutativa(int a, int b) => (a + b) == (b + a);
}
```

## Enlaces

- Documentación: https://fscheck.github.io/FsCheck/
