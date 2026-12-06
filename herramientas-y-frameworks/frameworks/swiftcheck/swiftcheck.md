# SwiftCheck

**Tipo:** Framework — property-based testing
**Lenguaje:** Swift
**Referencia oficial:** [github.com/typelift/SwiftCheck](https://github.com/typelift/SwiftCheck)

## Qué es

Librería de *property-based testing* para Swift, puerto de QuickCheck. Genera entradas aleatorias para tus **propiedades** y reduce automáticamente el contraejemplo.

## Características

- Generadores (`Arbitrary`) para tipos y combinaciones.
- Shrinking automático del fallo mínimo.
- API con `forAll` y `property`.
- Integración con XCTest.
- Útil para algoritmos, parsers y serialización.

## Ejemplo básico

```swift
import SwiftCheck
import XCTest

final class PropiedadesTests: XCTestCase {
    func testSumaConmutativa() {
        property("suma es conmutativa") <- forAll { (a: Int, b: Int) in
            return (a + b) == (b + a)
        }
    }
}
```

## Enlaces

- Documentación: https://github.com/typelift/SwiftCheck#readme
