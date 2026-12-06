# cargo-fuzz

**Tipo:** Herramienta — fuzzing
**Lenguaje:** Rust
**Referencia oficial:** [github.com/rust-fuzz/cargo-fuzz](https://github.com/rust-fuzz/cargo-fuzz)

## Qué es

Subcomando de Cargo que integra **libFuzzer** con Rust para *fuzz testing*: envía entradas aleatorias o malformadas a tu código para descubrir crashes y bugs.

## Características

- Configuración de *fuzz targets* con `cargo fuzz`.
- Integrado con libFuzzer (cobertura guiada).
- Detecta panics, crashes y UB (con sanitizers).
- Corpus gestionado automáticamente.
- Útil para parsers, codecs y protocolos.

## Ejemplo básico

```bash
cargo install cargo-fuzz

# crear un fuzz target
cargo fuzz init

# ejecutar el fuzzing
cargo fuzz run fuzz_target_1
```

```rust
// fuzz_targets/fuzz_target_1.rs
#![no_main]
use libfuzzer_sys::fuzz_target;

fuzz_target!(|data: &[u8]| {
    let _ = mi_parser(data); // si hace panic, se encontró un bug
});
```

## Enlaces

- Documentación: https://github.com/rust-fuzz/cargo-fuzz#readme
