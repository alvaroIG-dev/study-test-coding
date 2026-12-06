# Quick

**Tipo:** Framework — BDD / unitario
**Lenguaje:** Swift / Objective-C
**Referencia oficial:** [github.com/Quick/Quick](https://github.com/Quick/Quick)

## Qué es

Framework de test para Swift y Objective-C con sintaxis BDD (`describe`/`context`/`it`), inspirado en RSpec. Se combina con Nimble para matchers expresivos.

## Características

- DSL: `describe`, `context`, `it`, `beforeEach`, `afterEach`.
- Matchers de Nimble (`expect(x).to(equal(3))`).
- Organización legible de especificaciones.
- Integración con XCTest como backend.
- Ideal para especificaciones y suites grandes.

## Ejemplo básico

```swift
import Quick
import Nimble

final class CalculadoraSpec: QuickSpec {
    override class func spec() {
        describe("Calculadora") {
            context("suma") {
                it("suma dos números") {
                    expect(Calculadora.suma(1, 2)).to(equal(3))
                }
            }
        }
    }
}
```

## Enlaces

- Documentación: https://github.com/Quick/Quick#readme
