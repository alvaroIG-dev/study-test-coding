# Capybara

**Tipo:** Framework — E2E / feature tests
**Lenguaje:** Ruby
**Referencia oficial:** [teamcapybara.github.io/capybara](https://teamcapybara.github.io/capybara/)

## Qué es

Framework de test de aceptación para aplicaciones web en Ruby. Simula cómo un usuario interactúa con la página a través de una DSL amigable, integrado con RSpec, Cucumber, etc.

## Características

- DSL: `visit`, `fill_in`, `click_button`, `have_content`.
- Drivers: RackTest (rápido, sin navegador) y Selenium (navegador real).
- Matchers de contenido, CSS y XPath.
- Esperas automáticas de elementos.
- Ideal para feature tests y escenarios BDD.

## Ejemplo básico

```ruby
# spec/features/login_spec.rb
require 'rails_helper'

RSpec.feature 'Login', type: :feature do
  scenario 'accede con credenciales válidas' do
    visit '/login'
    fill_in 'Email', with: 'ana@example.com'
    fill_in 'Password', with: 'secreto'
    click_button 'Entrar'
    expect(page).to have_content 'Bienvenida'
  end
end
```

## Enlaces

- Documentación: https://teamcapybara.github.io/capybara/
