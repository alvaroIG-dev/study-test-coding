# reqwest

**Tipo:** Herramienta — cliente HTTP (para API testing)
**Lenguaje:** Rust
**Referencia oficial:** [docs.rs/reqwest](https://docs.rs/reqwest/)

## Qué es

Cliente HTTP de Rust (async y bloqueante). En testing se usa para **pruebas de integración de APIs**, a menudo junto a un servidor mock como WireMock.

## Características

- API async (`reqwest::Client`) y bloqueante (`reqwest::blocking`).
- Soporte de JSON, formularios, multipart, TLS y proxies.
- `.send().await`, `.json::<T>()`, `.status()`.
- Base de tokio.
- Ideal para tests de integración HTTP en Rust.

## Ejemplo básico

```rust
#[tokio::test]
async fn obtiene_usuario() {
    let resp = reqwest::get("https://api.example.com/usuarios/1")
        .await
        .unwrap();
    assert!(resp.status().is_success());
    let body: serde_json::Value = resp.json().await.unwrap();
    assert_eq!(body["nombre"], "Ana");
}
```

## Enlaces

- Documentación: https://docs.rs/reqwest/latest/reqwest/
