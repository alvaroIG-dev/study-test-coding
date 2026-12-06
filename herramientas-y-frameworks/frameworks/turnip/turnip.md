# Turnip

**Tipo:** Framework — BDD (sobre RSpec)
**Lenguaje:** Ruby
**Referencia oficial:** [github.com/jnicklas/turnip](https://github.com/jnicklas/turnip)

## Qué es

Extensión de RSpec que permite escribir escenarios **Gherkin** directamente dentro de los *feature specs* de RSpec, conectando pasos a bloques Ruby de forma ligera.

## Características

- Escenarios Gherkin en archivos `.feature`.
- Pasos definidos con `step` en `RSpec.feature`.
- Integración nativa con RSpec y Capybara.
- Sintaxis minimalista frente a Cucumber.
- Útil cuando ya usas RSpec y quieres BDD sin otro runner.

## Ejemplo básico

```gherkin
# spec/features/suma.feature
Feature: Suma
  Scenario: suma básica
    Given dos números 1 y 2
    When los sumo
    Then el resultado es 3
```

```ruby
# spec/features/steps/suma_steps.rb
RSpec.feature 'Suma' do
  step 'dos números :a y :b' do |a, b|
    @a, @b = a.to_i, b.to_i
  end

  step 'los sumo' do
    @r = @a + @b
  end

  step 'el resultado es :esperado' do |esperado|
    expect(@r).to eq(esperado.to_i)
  end
end
```

## Enlaces

- Documentación: https://github.com/jnicklas/turnip#readme
