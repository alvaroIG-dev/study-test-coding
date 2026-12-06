# cucumber-rust

**Tipo:** Framework — BDD
**Lenguaje:** Rust
**Referencia oficial:** [github.com/cucumber-rs/cucumber](https://github.com/cucumber-rs/cucumber)

## Qué es

Implementación de Cucumber para Rust. Ejecuta especificaciones **Gherkin** (Given/When/Then) conectadas a *step definitions* en Rust mediante macros.

## Características

- Archivos `.feature` con escenarios y *Scenario Outline*.
- Macros `#[given]`, `#[when]`, `#[then]`.
- Mundo (`World`) compartido entre pasos.
- Compatible con async y `tokio`.
- Integración con `cargo test`.

## Ejemplo básico

```gherkin
# features/suma.feature
Feature: Suma
  Scenario: suma básica
    Given dos números 1 y 2
    When los sumo
    Then el resultado es 3
```

```rust
use cucumber::{given, then, when, World};

#[derive(Debug, Default, World)]
struct Calc { a: i32, b: i32, r: i32 }

#[given(expr = "dos números {int} y {int}")]
fn dos_numeros(w: &mut Calc, a: i32, b: i32) { w.a = a; w.b = b; }

#[when(expr = "los sumo")]
fn sumo(w: &mut Calc) { w.r = w.a + w.b; }

#[then(expr = "el resultado es {int}")]
fn resultado(w: &mut Calc, esperado: i32) { assert_eq!(w.r, esperado); }
```

## Enlaces

- Documentación: https://github.com/cucumber-rs/cucumber#readme
