# rstest

**Tipo:** Framework — unitario (sobre #[test])
**Lenguaje:** Rust
**Referencia oficial:** [github.com/la10736/rstest](https://github.com/la10736/rstest)

## Qué es

Crate que amplía los tests de Rust con **fixtures** y **tests parametrizados**, evitando el boilerplate de configuración repetida.

## Características

- `#[fixture]` para crear datos reutilizables.
- `#[rstest]` con casos parametrizados (`#[case]`).
- Inyección de fixtures en los tests.
- Integración con `cargo test`.
- Menos duplicación de setup en tests.

## Ejemplo básico

```rust
use rstest::rstest;

#[rstest]
#[case(1, 2, 3)]
#[case(5, 5, 10)]
#[case(-1, 1, 0)]
fn suma_parametrizado(#[case] a: i32, #[case] b: i32, #[case] esperado: i32) {
    assert_eq!(suma(a, b), esperado);
}
```

## Enlaces

- Documentación: https://docs.rs/rstest/latest/rstest/
