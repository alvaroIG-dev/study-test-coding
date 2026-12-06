# Rantly

**Tipo:** Framework — property-based testing
**Lenguaje:** Ruby
**Referencia oficial:** [github.com/rantly-rb/rantly](https://github.com/rantly-rb/rantly)

## Qué es

Generador de datos aleatorios y *property-based testing* para Ruby, inspirado en QuickCheck. Genera valores y verifica **propiedades** con *shrinking* del contraejemplo.

## Características

- Generadores: `integer`, `string`, `array`, `range`, `choose`.
- API `property_of { ... }.check { |v| ... }`.
- Shrinking automático del fallo más simple.
- Extensiones para RSpec, Minitest y Test::Unit.
- Configurable con `RANTLY_COUNT`.

## Ejemplo básico

```ruby
require 'rantly'
require 'rantly/rspec_extensions'
require 'rantly/shrinks'

RSpec.describe 'Array' do
  it 'revertir dos veces devuelve el original' do
    property_of {
      array { integer }
    }.check { |xs|
      expect(xs.reverse.reverse).to eq(xs)
    }
  end
end
```

## Enlaces

- Documentación: https://github.com/rantly-rb/rantly#readme
