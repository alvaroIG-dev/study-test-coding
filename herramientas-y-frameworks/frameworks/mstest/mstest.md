# MSTest

**Tipo:** Framework — unitario
**Lenguaje:** C# (.NET)
**Referencia oficial:** [learn.microsoft.com — MSTest](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-with-mstest)

## Qué es

Framework de test oficial de Microsoft, integrado con Visual Studio y `dotnet test`. Es la opción por defecto en muchas plantillas de Visual Studio.

## Características

- Atributos `[TestMethod]`, `[TestClass]`, `[DataRow]`, `[TestInitialize]`.
- Aserciones con `Assert.AreEqual`, `Assert.ThrowsException`, etc.
- `[DataTestMethod]` + `[DataRow]` para data-driven.
- Integración nativa con Visual Studio Test Explorer.
- Paralelización configurable.

## Ejemplo básico

```csharp
using Microsoft.VisualStudio.TestTools.UnitTesting;

[TestClass]
public class CalculadoraTests
{
    [TestMethod]
    public void Suma_DosNumeros_RetornaTotal()
    {
        Assert.AreEqual(3, Calculadora.Suma(1, 2));
    }

    [DataTestMethod]
    [DataRow(1, 2, 3)]
    [DataRow(5, 5, 10)]
    public void Suma_Parametrizado(int a, int b, int esperado)
    {
        Assert.AreEqual(esperado, Calculadora.Suma(a, b));
    }
}
```

## Enlaces

- Documentación: https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-with-mstest
