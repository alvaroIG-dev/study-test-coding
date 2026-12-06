# Minitest

**Tipo:** Framework — unitario
**Lenguaje:** Ruby
**Referencia oficial:** [github.com/minitest/minitest](https://github.com/minitest/minitest)

## Qué es

Framework de test ligero de Ruby, incluido en la biblioteca estándar y usado por Rails por defecto. Ofrece aserciones, especificaciones y mocking con una huella mínima.

## Características

- Estilo clásico (`assert_equal`) o spec (`it`/`expect`).
- Aserciones y `assert_raises`.
- Mocking y stubbing integrados.
- Rápido y con pocas dependencias.
- `minitest/autorun` para ejecución directa.

## Ejemplo básico

```ruby
# calculadora_test.rb
require 'minitest/autorun'
require_relative 'calculadora'

class CalculadoraTest < Minitest::Test
  def test_suma
    assert_equal 3, Calculadora.new.suma(1, 2)
  end

  def test_divide_por_cero
    assert_raises(ZeroDivisionError) do
      Calculadora.new.divide(1, 0)
    end
  end
end
```

## Enlaces

- Documentación: https://github.com/minitest/minitest#readme
