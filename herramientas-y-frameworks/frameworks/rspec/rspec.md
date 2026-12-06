# RSpec

**Tipo:** Framework — unitario / integración (BDD-style)
**Lenguaje:** Ruby
**Referencia oficial:** [rspec.info](https://rspec.info/)

## Qué es

Framework de test para Ruby con una sintaxis legible orientada a BDD (`describe`/`context`/`it`). Es el estándar de la comunidad Ruby, junto a Minitest.

## Características

- DSL expresiva: `describe`, `context`, `it`, `expect`.
- Matchers ricos (`eq`, `include`, `match`, `be_within`, etc.).
- `let`, `subject` y hooks `before`/`after`.
- Mocks y stubs integrados (`allow`, `expect(...).to receive`).
- Ecosistema: rspec-rails, rspec-mocks, etc.

## Ejemplo básico

```ruby
# calculadora_spec.rb
require 'rspec'

RSpec.describe Calculadora do
  describe '#suma' do
    it 'suma dos números' do
      expect(Calculadora.new.suma(1, 2)).to eq(3)
    end
  end

  describe '#divide' do
    it 'lanza al dividir por cero' do
      expect { Calculadora.new.divide(1, 0) }
        .to raise_error(ZeroDivisionError)
    end
  end
end
```

## Enlaces

- Documentación: https://rspec.info/documentation/
