# Pest

**Tipo:** Framework — unitario (sobre PHPUnit)
**Lenguaje:** PHP
**Referencia oficial:** [pestphp.com](https://pestphp.com/)

## Qué es

Framework de test para PHP con una API elegante y minimalista construida sobre PHPUnit. Su sintaxis funcional reduce el boilerplate de las clases de test.

## Características

- Funciones `test()`, `it()`, `expect()`, `toBe()`.
- Expectation API fluida (`expect($x)->toBe(3)`).
- Hooks `beforeEach`, `afterEach` sin clases.
- Datasets para data-driven.
- 100% compatible con el ecosistema PHPUnit.

## Ejemplo básico

```php
<?php
test('suma dos números', function () {
    expect(Calculadora::suma(1, 2))->toBe(3);
});

it('lanza al dividir por cero', function () {
    expect(fn() => Calculadora::divide(1, 0))
        ->toThrow(DivisionByZeroError::class);
});
```

## Enlaces

- Documentación: https://pestphp.com/docs/
