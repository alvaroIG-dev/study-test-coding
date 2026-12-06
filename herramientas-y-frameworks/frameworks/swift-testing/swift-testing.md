# Swift Testing

**Tipo:** Framework — unitario (moderno)
**Lenguaje:** Swift
**Referencia oficial:** [developer.apple.com — Swift Testing](https://developer.apple.com/documentation/testing)

## Qué es

El nuevo framework de test de Apple (introducido en 2024), diseñado para Swift con concurrencia y macros. Sustituto moderno de XCTest para tests unitarios.

## Características

- Atributo `@Test` en funciones libres o métodos.
- Macros `#expect` y `#require` para aserciones expresivas.
- Traits para personalizar (nombre, tags, condiciones, límites de tiempo).
- Suites con `@Suite` y tipos (struct, actor, class).
- Ejecución paralela en proceso y soporte de async/await.
- Multiplataforma (Apple, Linux, Windows).

## Ejemplo básico

```swift
import Testing

@Test func sumaDosNumeros() {
    #expect(Calculadora.suma(1, 2) == 3)
}

@Test("suma es conmutativa")
func sumaConmutativa() {
    #expect(Calculadora.suma(2, 3) == Calculadora.suma(3, 2))
}
```

## Enlaces

- Documentación: https://developer.apple.com/documentation/testing
