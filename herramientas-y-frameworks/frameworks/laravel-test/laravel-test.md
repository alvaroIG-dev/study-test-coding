# Laravel Test

**Tipo:** Framework — integración / feature (Laravel)
**Lenguaje:** PHP (Laravel)
**Referencia oficial:** [laravel.com/docs/testing](https://laravel.com/docs/testing)

## Qué es

Capacidades de testing integradas en el framework Laravel, construidas sobre PHPUnit/Pest. Permiten probar rutas HTTP, base de datos, colas y notificaciones con una API fluida.

## Características

- Tests *feature* con `$this->get()`, `post()`, `assertStatus()`.
- Factories de modelos para generar datos de prueba.
- `RefreshDatabase` para base de datos aislada por test.
- Mocks de servicios (`Mail::fake()`, `Queue::fake()`).
- Tests de consola, jobs y eventos.

## Ejemplo básico

```php
<?php
namespace Tests\Feature;

use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class UsuarioTest extends TestCase
{
    use RefreshDatabase;

    public function test_lista_usuarios(): void
    {
        $response = $this->getJson('/api/usuarios');
        $response->assertStatus(200);
    }
}
```

## Enlaces

- Documentación: https://laravel.com/docs/testing
