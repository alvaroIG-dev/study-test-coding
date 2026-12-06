# XCUITest

**Tipo:** Framework — UI / E2E (iOS, macOS, etc.)
**Lenguaje:** Swift / Objective-C
**Referencia oficial:** [developer.apple.com — XCUITest](https://developer.apple.com/documentation/xctest/user_interface_tests)

## Qué es

Framework de test de interfaz de usuario de Apple. Automatiza la app real en simulador o dispositivo: lanzar, tocar, escribir y verificar elementos de la UI.

## Características

- `XCUIApplication` para lanzar la app.
- Consultas de elementos (`app.buttons`, `app.staticTexts`).
- Acciones (`tap()`, `typeText()`, `swipe()`) y aserciones (`exists`).
- Grabación de tests desde Xcode.
- Funciona en simuladores y dispositivos físicos.

## Ejemplo básico

```swift
import XCTest

final class LoginUITests: XCTestCase {
    func testLoginExitoso() {
        let app = XCUIApplication()
        app.launch()

        app.textFields["email"].tap()
        app.textFields["email"].typeText("ana@example.com")
        app.secureTextFields["password"].tap()
        app.secureTextFields["password"].typeText("secreto")
        app.buttons["Entrar"].tap()

        XCTAssertTrue(app.staticTexts["Bienvenida"].exists)
    }
}
```

## Enlaces

- Documentación: https://developer.apple.com/documentation/xctest/user_interface_tests
