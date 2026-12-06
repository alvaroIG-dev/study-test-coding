# WireMock (Rust)

**Tipo:** Herramienta — mock server HTTP (para API testing)
**Lenguaje:** Rust
**Referencia oficial:** [github.com/LukeMathWalker/wiremock-rs](https://github.com/LukeMathWalker/wiremock-rs)

## Qué es

Servidor HTTP de prueba para Rust. Levanta un endpoint local que devuelve respuestas predefinidas, permitiendo aislar tus tests de integración de APIs externas.

## Características

- Define stubs con `Mock::given(...).respond_with(...)`.
- Empareja por método, ruta, headers y cuerpo.
- Verificación de peticiones recibidas (`received_requests`).
- Ciclo de vida gestionado por el test.
- Útil junto a `reqwest` para pruebas de integración.

## Ejemplo básico

```rust
use wiremock::{MockServer, Mock, ResponseTemplate};
use wiremock::matchers::{method, path};

#[tokio::test]
async fn test_consulta_api() {
    let server = MockServer::start().await;

    Mock::given(method("GET"))
        .and(path("/usuarios/1"))
        .respond_with(ResponseTemplate::new(200)
            .set_body_json(serde_json::json!({"nombre": "Ana"})))
        .mount(&server)
        .await;

    // usar server.uri() como base URL en tu cliente
}
```

## Enlaces

- Documentación: https://docs.rs/wiremock/latest/wiremock/
