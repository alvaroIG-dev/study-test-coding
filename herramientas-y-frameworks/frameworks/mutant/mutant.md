# Mutant

**Tipo:** Framework — mutation testing
**Lenguaje:** Ruby
**Referencia oficial:** [github.com/mbj/mutant](https://github.com/mbj/mutant)

## Qué es

Framework de *mutation testing* para Ruby. Introduce **mutaciones** en el código y ejecuta RSpec/Minitest para comprobar cuántos mutantes detecta la suite, evaluando su efectividad real.

## Características

- Mutadores para operadores, condiciones y literales.
- Informe de supervivientes y cobertura de mutación.
- Integración con RSpec y Minitest.
- Ejecución incremental por sujeto.
- Útil para detectar tests débiles.

## Ejemplo básico

```bash
gem install mutant-rspec

# ejecutar sobre una clase
bundle exec mutant run --include lib --require calculadora \
  --use rspec "Calculadora#suma"
```

## Enlaces

- Documentación: https://github.com/mbj/mutant#readme
