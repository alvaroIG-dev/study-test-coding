# ASP.NET Test

**Tipo:** Framework — tests de integración (ASP.NET Core)
**Lenguaje:** C# (.NET)
**Referencia oficial:** [learn.microsoft.com — ASP.NET Core test](https://learn.microsoft.com/en-us/aspnet/core/test/)

## Qué es

Conjunto de herramientas oficiales para probar aplicaciones ASP.NET Core, incluyendo **integration tests** con `WebApplicationFactory` que levanta el servidor en memoria.

## Características

- `WebApplicationFactory<T>` para tests de integración sin puerto real.
- Cliente HTTP en memoria (`HttpClient`) para probar endpoints.
- `WebApplicationFactory` permite reemplazar servicios por fakes.
- Tests de controladores, middleware, autenticación y filtros.
- Integración con xUnit/NUnit/MSTest.

## Ejemplo básico

```csharp
using Microsoft.AspNetCore.Mvc.Testing;
using Xunit;

public class ApiTests : IClassFixture<WebApplicationFactory<Program>>
{
    private readonly HttpClient _client;

    public ApiTests(WebApplicationFactory<Program> factory)
    {
        _client = factory.CreateClient();
    }

    [Fact]
    public async Task Get_Usuarios_DevuelveOk()
    {
        var response = await _client.GetAsync("/usuarios");
        response.EnsureSuccessStatusCode();
    }
}
```

## Enlaces

- Documentación: https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests
