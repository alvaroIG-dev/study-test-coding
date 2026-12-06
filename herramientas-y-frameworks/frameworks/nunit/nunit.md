# NUnit

**Tipo:** Framework — unitario
**Lenguaje:** C# (.NET)
**Referencia oficial:** [nunit.org](https://nunit.org/)

## Qué es

Uno de los frameworks de test más veteranos y populares de .NET. Ofrece una API rica con atributos, constraints y soporte de datos, y funciona en todas las plataformas .NET.

## Características

- Atributos `[Test]`, `[TestCase]`, `[TestCaseSource]`, `[SetUp]`, `[TearDown]`.
- Modelo de aserciones por *constraints* (`Assert.That(x, Is.EqualTo(3)`).
- `[Theory]` con `[TestCase]` para data-driven.
- Categorías (`[Category]`) y ejecución paralela.
- Integración con `dotnet test` y adaptadores de IDE.

## Ejemplo básico

```csharp
using NUnit.Framework;

public class CalculadoraTests
{
    [Test]
    public void Suma_DosNumeros_RetornaTotal()
    {
        Assert.That(Calculadora.Suma(1, 2), Is.EqualTo(3));
    }

    [TestCase(1, 2, 3)]
    [TestCase(5, 5, 10)]
    public void Suma_Parametrizado(int a, int b, int esperado)
    {
        Assert.That(Calculadora.Suma(a, b), Is.EqualTo(esperado));
    }
}
```

## Enlaces

- Documentación: https://docs.nunit.org/
