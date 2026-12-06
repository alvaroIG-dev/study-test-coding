# Codeception

**Tipo:** Framework — unitario / integración / E2E
**Lenguaje:** PHP
**Referencia oficial:** [codeception.com](https://codeception.com/)

## Qué es

Framework de test todo-en-uno para PHP que unifica en un solo lugar tests **unitarios, funcionales y de aceptación** (BDD), con soporte de navegador vía WebDriver.

## Características

- Suites: Unit, Functional, Acceptance.
- DSL tipo BDD (`$I->amOnPage()`, `$I->see()`, `$I->click()`).
- Soporte de Selenium WebDriver y PhpBrowser.
- Integración con frameworks (Symfony, Laravel, Yii).
- Módulos y helpers extensibles.

## Ejemplo básico

```php
<?php
// tests/Acceptance/LoginCest.php
class LoginCest
{
    public function accede(\AcceptanceTester $I): void
    {
        $I->amOnPage('/login');
        $I->fillField('email', 'ana@example.com');
        $I->fillField('password', 'secreto');
        $I->click('Entrar');
        $I->see('Bienvenida');
    }
}
```

## Enlaces

- Documentación: https://codeception.com/docs/Introduction
