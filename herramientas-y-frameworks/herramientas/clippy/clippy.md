# Clippy

**Tipo:** Herramienta — linter (análisis estático)
**Lenguaje:** Rust
**Referencia oficial:** [github.com/rust-lang/rust-clippy](https://github.com/rust-lang/rust-clippy)

## Qué es

El linter oficial de Rust. Analiza el código y detecta errores comunes, código no idiomático y mejoras, con cientos de *lints* categorizados.

## Características

- Cientos de lints (correctness, style, performance, pedantic).
- Sugerencias con corrección automática (`cargo clippy --fix`).
- Integrado en el toolchain de Rust.
- Configuración por crate con `#[allow(clippy::...)]`.
- Base del control de calidad en Rust.

## Ejemplo básico

```bash
cargo clippy            # análisis
cargo clippy -- -D warnings   # tratar avisos como errores
cargo clippy --fix      # aplicar correcciones
```

```rust
// antes: if x == true
// clippy sugiere: if x
```

## Enlaces

- Documentación: https://doc.rust-lang.org/clippy/
