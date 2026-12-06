# Moq

**Tipo:** Framework — mocking (dobles de prueba)
**Lenguaje:** C# (.NET)
**Referencia oficial:** [github.com/devlooped/moq](https://github.com/devlooped/moq)

## Qué es

Librería de mocking para .NET basada en LINQ y expresiones lambda. Permite crear **mocks** de interfaces y clases, definir comportamientos y verificar interacciones con una sintaxis fluida.

## Características

- Creación con `new Mock<IServicio>()`.
- Stubbing con `Setup(...).Returns(...)`.
- Verificación con `Verify(...)` y `Times`.
- Soporta mocks estrictos y sueltos (loose).
- Uso combinado con xUnit, NUnit o MSTest.

## Ejemplo básico

```csharp
using Moq;
using Xunit;

public class PedidoServiceTests
{
    [Fact]
    public void Comprar_ConStock_Confirma()
    {
        var repo = new Mock<IRepositorio>();
        repo.Setup(r => r.TieneStock("A1")).Returns(true);

        var service = new PedidoService(repo.Object);
        bool resultado = service.Comprar("A1");

        Assert.True(resultado);
        repo.Verify(r => r.TieneStock("A1"), Times.Once);
    }
}
```

## Enlaces

- Documentación: https://github.com/devlooped/moq#readme
