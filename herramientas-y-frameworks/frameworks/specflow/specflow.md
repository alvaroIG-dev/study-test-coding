# SpecFlow

**Tipo:** Framework — BDD
**Lenguaje:** C# (.NET)
**Referencia oficial:** [specflow.org](https://specflow.org/)

> ⚠️ **Estado:** SpecFlow fue **retirado** por Tricentis (enero de 2025). El proyecto y sus repositorios de GitHub fueron archivados o privatizados, y la documentación original (`docs.specflow.org`) ya no está disponible. Se mantiene aquí por referencia histórica.

## Qué es

Framework de BDD para .NET basado en Cucumber. Ejecuta especificaciones **Gherkin** (Given/When/Then) y las conecta con *step definitions* en C#, integrado con Visual Studio.

## Características

- Archivos `.feature` con escenarios y *Scenario Outline*.
- Step definitions con atributos `[Given]`, `[When]`, `[Then]`.
- Generación de pasos desde el IDE (SpecFlow extension).
- Binding con tablas y datos.
- Reportes y ejecución con `dotnet test`.

## Ejemplo básico

```gherkin
# Calculadora.feature
Feature: Suma
  Scenario: suma básica
    Given dos números 1 y 2
    When los sumo
    Then el resultado es 3
```

```csharp
using TechTalk.SpecFlow;
using Xunit;

[Binding]
public class PasosCalculadora
{
    private int _a, _b, _r;

    [Given(@"dos números (.*) y (.*)")]
    public void DadoDosNumeros(int a, int b) { _a = a; _b = b; }

    [When(@"los sumo")]
    public void CuandoSumo() { _r = _a + _b; }

    [Then(@"el resultado es (.*)")]
    public void EntoncesResultado(int esperado) => Assert.Equal(esperado, _r);
}
```

## Enlaces

- Paquete NuGet: https://www.nuget.org/packages/SpecFlow
- Sitio oficial (aviso de retirada): https://specflow.org/
