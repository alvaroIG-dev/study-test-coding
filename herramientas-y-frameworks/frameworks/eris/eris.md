# Eris

**Tipo:** Framework — property-based testing
**Lenguaje:** PHP
**Referencia oficial:** [github.com/giorgiosironi/eris](https://github.com/giorgiosironi/eris)

## Qué es

Librería de *property-based testing* para PHP, inspirada en QuickCheck. Genera datos aleatorios para tus **propiedades** y reduce automáticamente el contraejemplo.

## Características

- Generadores para enteros, strings, arrays, etc.
- Shrinking automático del fallo más simple.
- Integración con PHPUnit.
- Útil para algoritmos y serialización.
- Alternativa PHP a Hypothesis/QuickCheck.

## Ejemplo básico

```php
<?php
use Eris\Generator;
use Eris\TestTrait;

class PropiedadesTest extends \PHPUnit\Framework\TestCase
{
    use TestTrait;

    public function testSumaConmutativa(): void
    {
        $this->forAll(
            Generator\int(),
            Generator\int()
        )->then(function ($a, $b) {
            $this->assertSame($a + $b, $b + $a);
        });
    }
}
```

## Enlaces

- Documentación: https://github.com/giorgiosironi/eris#readme
