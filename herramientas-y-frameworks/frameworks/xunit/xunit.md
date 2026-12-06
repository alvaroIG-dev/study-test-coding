# xUnit

**Tipo:** Framework — unitario
**Lenguaje:** C# (.NET)
**Referencia oficial:** [xunit.net](https://xunit.net/)

## Qué es

Framework de test moderno y extensible para .NET. Es el recomendado por defecto en muchos proyectos de ASP.NET Core y destaca por su aislamiento por clase y su modelo de extensibilidad.

## Características

- Atributos `[Fact]` (un caso) y `[Theory]` (con `[InlineData]`/`[MemberData]`).
- `Assert` con aserciones claras (`Assert.Equal`, `Assert.Throws`).
- Aislamiento: nueva instancia de la clase por cada test.
- Fixtures y `IClassFixture` para compartir contexto.
- Integración total con `dotnet test` y CI.

## Ejemplo básico

```csharp
using Xunit;

public class CalculadoraTests
{
    [Fact]
    public void Suma_DosNumeros_RetornaTotal()
    {
        Assert.Equal(3, Calculadora.Suma(1, 2));
    }

    [Theory]
    [InlineData(1, 2, 3)]
    [InlineData(5, 5, 10)]
    public void Suma_Parametrizado(int a, int b, int esperado)
    {
        Assert.Equal(esperado, Calculadora.Suma(a, b));
    }
}
```

## Enlaces

- Documentación: https://xunit.net/docs/getting-started/netcore/cmdline
