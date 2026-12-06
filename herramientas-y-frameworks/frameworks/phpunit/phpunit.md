# PHPUnit

**Tipo:** Framework — unitario / integración
**Lenguaje:** PHP
**Referencia oficial:** [phpunit.de](https://phpunit.de/)

## Qué es

El framework de test estándar de facto para PHP. Proporciona runner, aserciones, mocks, cobertura y un rico ecosistema de extensiones.

## Características

- Clases de test que extienden `PHPUnit\Framework\TestCase`.
- Aserciones: `assertEquals`, `assertSame`, `expectException`, etc.
- Dobles de prueba: `createMock`, `createStub`.
- Data providers con `@dataProvider`.
- Cobertura de código y reportes (clover, HTML, JUnit XML).

## Ejemplo básico

```php
<?php
use PHPUnit\Framework\TestCase;

final class CalculadoraTest extends TestCase
{
    public function testSuma(): void
    {
        $this->assertSame(3, Calculadora::suma(1, 2));
    }

    public function testDividePorCero(): void
    {
        $this->expectException(DivisionByZeroError::class);
        Calculadora::divide(1, 0);
    }
}
```

## Enlaces

- Documentación: https://docs.phpunit.de/
