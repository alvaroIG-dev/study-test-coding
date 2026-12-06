# proptest

**Tipo:** Framework — property-based testing
**Lenguaje:** Rust
**Referencia oficial:** [proptest-rs.github.io/proptest](https://proptest-rs.github.io/proptest/)

## Qué es

Framework de *property-based testing* para Rust, inspirado en QuickCheck e Hypothesis. Genera entradas aleatorias para tus **propiedades** y reduce automáticamente el contraejemplo mínimo.

## Características

- Estrategias (`prop::strategy`) para generar datos.
- Shrinking automático del fallo más simple.
- Macros `proptest!` para definir propiedades.
- Soporte de semillas reproducibles.
- Ideal para algoritmos, serialización y parsers.

## Ejemplo básico

```rust
use proptest::prelude::*;

proptest! {
    #[test]
    fn revertir_dos_veces(v in prop::collection::vec(0..100i32, 0..100)) {
        let mut r: Vec<i32> = v.clone();
        r.reverse();
        r.reverse();
        prop_assert_eq!(r, v);
    }
}
```

## Enlaces

- Documentación: https://proptest-rs.github.io/proptest/intro.html
