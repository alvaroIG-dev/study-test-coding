# Behat

**Tipo:** Framework — BDD
**Lenguaje:** PHP
**Referencia oficial:** [docs.behat.org](https://docs.behat.org/)

## Qué es

Framework de BDD para PHP, precursor de Cucumber. Ejecuta especificaciones **Gherkin** (Given/When/Then) conectadas a *step definitions* en PHP.

## Características

- Archivos `.feature` con escenarios y *Scenario Outline*.
- Step definitions en clases `FeatureContext`.
- Contextos y hooks (`@BeforeScenario`, `@AfterScenario`).
- Integración con PHPUnit y Symfony.
- Reportes y perfiles de configuración.

## Ejemplo básico

```gherkin
# features/suma.feature
Feature: Suma
  Scenario: suma básica
    Given dos números 1 y 2
    When los sumo
    Then el resultado es 3
```

```php
<?php
use Behat\Behat\Context\Context;
use PHPUnit\Framework\Assert;

class FeatureContext implements Context
{
    private int $a, $b, $r;

    /** @Given dos números :a y :b */
    public function dosNumeros(int $a, int $b): void
    {
        $this->a = $a; $this->b = $b;
    }

    /** @When los sumo */
    public function sumo(): void
    {
        $this->r = $this->a + $this->b;
    }

    /** @Then el resultado es :esperado */
    public function resultado(int $esperado): void
    {
        Assert::assertSame($esperado, $this->r);
    }
}
```

## Enlaces

- Documentación: https://docs.behat.org/en/latest/
