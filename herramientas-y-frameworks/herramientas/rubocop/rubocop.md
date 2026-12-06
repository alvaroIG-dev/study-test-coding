# RuboCop

**Tipo:** Herramienta — linter y formateador (análisis estático)
**Lenguaje:** Ruby
**Referencia oficial:** [rubocop.org](https://rubocop.org/)

## Qué es

Linter y formateador de código para Ruby, basado en la guía de estilo de la comunidad. Detecta problemas de estilo y calidad, y corrige muchos de forma automática.

## Características

- Cientos de *cops* (reglas) de estilo, linting y métricas.
- Corrección automática con `rubocop -a` / `-A`.
- Extensiones: rubocop-rails, rubocop-rspec, rubocop-performance.
- Configuración en `.rubocop.yml`.
- Integración con CI y editores.

## Ejemplo básico

```bash
gem install rubocop

rubocop                 # analiza
rubocop -A              # corrige automáticamente
rubocop --auto-gen-config
```

## Enlaces

- Documentación: https://docs.rubocop.org/
