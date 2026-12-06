# cargo-mutants

**Tipo:** Framework — mutation testing
**Lenguaje:** Rust
**Referencia oficial:** [github.com/sourcefrog/cargo-mutants](https://github.com/sourcefrog/cargo-mutants)

## Qué es

Herramienta de *mutation testing* para Rust, instalable como subcomando de Cargo. Introduce **mutaciones** en el código y ejecuta los tests para comprobar cuántos mutantes sobreviven.

## Características

- Mutadores para operadores, condiciones y valores.
- Informe de mutantes no detectados (*missed mutants*).
- Ejecución incremental y por archivo.
- Integración con `cargo test`.
- Útil para medir la calidad real de la suite.

## Ejemplo básico

```bash
cargo install cargo-mutants

# ejecutar sobre el crate actual
cargo mutants

# listar los mutantes no detectados
cargo mutants --list-mutants
```

## Enlaces

- Documentación: https://github.com/sourcefrog/cargo-mutants#readme
