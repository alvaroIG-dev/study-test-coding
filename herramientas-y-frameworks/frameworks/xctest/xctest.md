# XCTest

**Tipo:** Framework — unitario / UI / performance
**Lenguaje:** Swift / Objective-C
**Referencia oficial:** [developer.apple.com — XCTest](https://developer.apple.com/documentation/xctest)

## Qué es

El framework de test oficial de Apple para Xcode. Permite tests unitarios, de rendimiento y de UI (junto a XCUITest), integrado en el flujo de Xcode y Swift Package Manager.

## Características

- Clases que heredan de `XCTestCase` con métodos `test*`.
- Aserciones `XCTAssertEqual`, `XCTAssertTrue`, `XCTAssertThrowsError`.
- `setUp`/`tearDown` para preparar y limpiar estado.
- Tests de rendimiento con `measure {}`.
- Integración total con Xcode y `swift test`.

## Ejemplo básico

```swift
import XCTest

final class CalculadoraTests: XCTestCase {
    func testSuma() {
        XCTAssertEqual(Calculadora.suma(1, 2), 3)
    }

    func testDividePorCero() {
        XCTAssertThrowsError(try Calculadora.divide(1, 0))
    }
}
```

## Enlaces

- Documentación: https://developer.apple.com/documentation/xctest
