# #[test] (Rust built-in)

**Tipo:** Framework — unitario (integrado en el lenguaje)
**Lenguaje:** Rust
**Referencia oficial:** [Rust Book — Writing tests](https://doc.rust-lang.org/book/ch11-01-writing-tests.html)

## Qué es

Soporte de testing nativo de Rust. Con el atributo `#[test]` marcas funciones de test, y `cargo test` las descubre y ejecuta. Incluye aserciones, tests de integración y documentación.

## Características

- Atributos `#[test]`, `#[should_panic]`, `#[ignore]`.
- Macros de aserción: `assert!`, `assert_eq!`, `assert_ne!`.
- Tests unitarios en el mismo módulo (`#[cfg(test)]`) e integración en `tests/`.
- Documentación ejecutable con `///` + doctests.
- `cargo test` gestiona compilación, ejecución y filtrado.

## Ejemplo básico

```rust
pub fn suma(a: i32, b: i32) -> i32 {
    a + b
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn suma_dos_numeros() {
        assert_eq!(suma(1, 2), 3);
    }

    #[test]
    #[should_panic]
    fn panico_si_se_espera() {
        panic!("este test espera un panic");
    }
}
```

## Enlaces

- Documentación: https://doc.rust-lang.org/book/ch11-01-writing-tests.html
