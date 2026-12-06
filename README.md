# Investigación sobre Testing de Software

Repositorio de documentación y referencia **agnóstico al lenguaje** sobre testing de software. Reúne, en un único lugar, una taxonomía completa de los tipos de test, las metodologías, las buenas prácticas y un catálogo de **96 herramientas y frameworks** organizados por lenguaje, cada uno con su guía básica.

> Ideal tanto para **aprendizaje** como para **consulta profesional** durante el desarrollo.

---

## Contenido del repositorio

```
investigacion-test/
├── README.md                         ← este archivo
├── investigacion-testing.md          ← documento principal (la guía completa)
└── herramientas-y-frameworks/        ← guías básicas por herramienta/framework
    ├── README.md                     ← índice de las guías
    ├── frameworks/                   ← 76 frameworks de test
    │   ├── junit-5/junit-5.md
    │   ├── pytest/pytest.md
    │   ├── playwright/playwright.md
    │   └── ...
    └── herramientas/                 ← 20 herramientas complementarias
        ├── eslint/eslint.md
        ├── mypy/mypy.md
        ├── cargo-fuzz/cargo-fuzz.md
        └── ...
```

---

## Documento principal — [`investigacion-testing.md`](investigacion-testing.md)

Guía exhaustiva dividida en 8 secciones:

| # | Sección | Contenido |
|---|---|---|
| 1 | [Fundamentos del testing](investigacion-testing.md#1-fundamentos-del-testing) | Verificación vs. validación, principios F.I.R.S.T., pirámide y trofeo de test, conceptos básicos |
| 2 | [Taxonomía completa de tipos de test](investigacion-testing.md#2-taxonomía-completa-de-tipos-de-test) | Por alcance, enfoque de conocimiento, propósito, metodología, estado de ejecución, casos especiales y *metamorphic testing* |
| 3 | [Herramientas y frameworks por lenguaje](investigacion-testing.md#3-herramientas-y-frameworks-por-lenguaje) | Mapa de herramientas por lenguaje y tipo de test |
| 4 | [Buenas prácticas y anti-patrones](investigacion-testing.md#4-buenas-prácticas-y-anti-patrones) | Tests mantenibles, naming, aislamiento, determinismo, CI/CD, gestión de datos de prueba |
| 5 | [Tendencias y futuro](investigacion-testing.md#5-tendencias-y-futuro) | IA en testing, shift-left/right, contract testing, testing de modelos de IA/ML |
| 6 | [Tabla resumen final](investigacion-testing.md#6-tabla-resumen-final) | Resumen comparativo de todos los tipos de test |
| 7 | [Glosario](investigacion-testing.md#7-glosario) | Definiciones rápidas de los términos clave |
| 8 | [Fuentes y referencias](investigacion-testing.md#8-fuentes-y-referencias) | Enlaces a estándares, conceptos y herramientas |

---

## Guías de herramientas y frameworks — [`herramientas-y-frameworks/`](herramientas-y-frameworks/README.md)

Colección de **96 guías básicas** —una por herramienta o framework— citadas en la sección 3 del documento principal. Cada guía sigue la misma estructura: qué es, características, ejemplo básico y enlaces.

- **`frameworks/`** — 76 frameworks de test: unitarios, integración/E2E, BDD, property-based, mutation, mocking y UI.
- **`herramientas/`** — 20 herramientas complementarias: linters, análisis estático, chequeo de tipos, fuzzers, clientes/mock de API, migraciones y arquitectura.

Consulta el índice completo en [`herramientas-y-frameworks/README.md`](herramientas-y-frameworks/README.md).

---

## Lenguajes cubiertos

| Lenguaje | Frameworks representativos |
|---|---|
| **Java** | JUnit 5, TestNG, Mockito, Spring Test, Testcontainers, REST Assured, Cucumber-JVM, jqwik, PIT |
| **JavaScript/TypeScript** | Jest, Vitest, Mocha, Supertest, Testing Library, Playwright, Cypress, fast-check, Stryker |
| **Python** | pytest, unittest, Selenium, Behave, pytest-bdd, Hypothesis, mutmut |
| **C#** | xUnit, NUnit, MSTest, Moq, SpecFlow, FsCheck, Stryker.NET |
| **Go** | testing (std), testify, httptest, Godog, Rapid, go-mutesting |
| **Rust** | #[test], rstest, cucumber-rust, proptest, cargo-mutants |
| **PHP** | PHPUnit, Pest, Laravel Test, Codeception, Behat, Eris, Infection |
| **Ruby** | RSpec, Minitest, Capybara, Turnip, Rantly, Mutant |
| **C/C++** | GoogleTest, Catch2, CppUTest, CTest, Cucumber-cpp, RapidCheck, Mull |
| **Kotlin** | kotlin.test, MockK, Ktor test, Compose UI Test, Kotest |
| **Swift** | XCTest, Swift Testing, XCUITest, Quick, SwiftCheck |

---

## Estadísticas

- **1** documento principal de referencia.
- **96** guías de herramientas/frameworks (76 frameworks + 20 herramientas).
- **11** lenguajes cubiertos.
- **20+** tipos de test documentados (unitario, integración, E2E, UAT, humo, sanidad, regresión, rendimiento, seguridad, contract, property-based, mutation, fuzz, metamorphic, etc.).

---

## Cómo usar este repositorio

1. **Para aprender**: empieza por las secciones [1](investigacion-testing.md#1-fundamentos-del-testing) y [2](investigacion-testing.md#2-taxonomía-completa-de-tipos-de-test) del documento principal.
2. **Para elegir una herramienta**: consulta la tabla de la [sección 3](investigacion-testing.md#3-herramientas-y-frameworks-por-lenguaje) o el índice de [`herramientas-y-frameworks/`](herramientas-y-frameworks/README.md).
3. **Para profundizar en una herramienta**: abre su guía en `frameworks/` o `herramientas/`.
4. **Para consulta rápida**: usa la [tabla resumen](investigacion-testing.md#6-tabla-resumen-final) o el [glosario](investigacion-testing.md#7-glosario).
5. **Para citar o ampliar**: revisa las [fuentes y referencias](investigacion-testing.md#8-fuentes-y-referencias).
