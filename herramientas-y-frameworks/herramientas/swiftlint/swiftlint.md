# SwiftLint

**Tipo:** Herramienta — linter (análisis estático)
**Lenguaje:** Swift
**Referencia oficial:** [github.com/realm/SwiftLint](https://github.com/realm/SwiftLint)

## Qué es

Linter de facto para Swift. Aplica las convenciones de estilo de Swift y detecta problemas de calidad, con corrección automática de muchos de ellos.

## Características

- Cientos de reglas (estilo, idiomatic, lint, performance).
- Corrección automática con `swiftlint --fix`.
- Configuración en `.swiftlint.yml`.
- Integración con Xcode (build phase) y CI.
- Reglas personalizadas vía regex.

## Ejemplo básico

```bash
brew install swiftlint

swiftlint          # analiza
swiftlint --fix    # corrige
swiftlint lint --strict
```

```yaml
# .swiftlint.yml
disabled_rules:
  - trailing_whitespace
line_length: 120
```

## Enlaces

- Documentación: https://github.com/realm/SwiftLint#readme
