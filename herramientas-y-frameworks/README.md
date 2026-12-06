# Guías básicas de herramientas y frameworks de testing

Colección de guías básicas —una por herramienta/framework— citadas en la sección 3 de [`investigacion-testing.md`](../investigacion-testing.md).

La carpeta está dividida en dos:

- **[`frameworks/`](frameworks/)** — frameworks de test (unitarios, integración/E2E, BDD, property-based, mutation, mocking, UI).
- **[`herramientas/`](herramientas/)** — herramientas complementarias (linters, análisis estático, chequeo de tipos, fuzzers, clientes/mock de API, migraciones, arquitectura).

## Índice de frameworks

| Framework | Lenguaje | Tipo |
|---|---|---|
| [JUnit 5](frameworks/junit-5/junit-5.md) | Java | Unitario |
| [TestNG](frameworks/testng/testng.md) | Java | Unitario |
| [Mockito](frameworks/mockito/mockito.md) | Java | Mocking |
| [Spring Test](frameworks/spring-test/spring-test.md) | Java | Integración |
| [Testcontainers](frameworks/testcontainers/testcontainers.md) | Multi-lenguaje | Integración |
| [REST Assured](frameworks/rest-assured/rest-assured.md) | Java | API |
| [Cucumber-JVM](frameworks/cucumber-jvm/cucumber-jvm.md) | Java/Kotlin | BDD |
| [jqwik](frameworks/jqwik/jqwik.md) | Java | Property-based |
| [PIT](frameworks/pit/pit.md) | Java | Mutation |
| [Jest](frameworks/jest/jest.md) | JavaScript/TypeScript | Unitario |
| [Vitest](frameworks/vitest/vitest.md) | JavaScript/TypeScript | Unitario |
| [Mocha](frameworks/mocha/mocha.md) | JavaScript/TypeScript | Unitario |
| [Supertest](frameworks/supertest/supertest.md) | JavaScript/TypeScript | API |
| [Testing Library](frameworks/testing-library/testing-library.md) | JavaScript/TypeScript | UI/Componente |
| [Playwright](frameworks/playwright/playwright.md) | Multi-lenguaje | E2E |
| [Cypress](frameworks/cypress/cypress.md) | JavaScript/TypeScript | E2E |
| [Cucumber.js](frameworks/cucumber-js/cucumber-js.md) | JavaScript/TypeScript | BDD |
| [Jest-Cucumber](frameworks/jest-cucumber/jest-cucumber.md) | JavaScript/TypeScript | BDD |
| [fast-check](frameworks/fast-check/fast-check.md) | JavaScript/TypeScript | Property-based |
| [Stryker](frameworks/stryker/stryker.md) | JavaScript/TypeScript | Mutation |
| [pytest](frameworks/pytest/pytest.md) | Python | Unitario |
| [unittest](frameworks/unittest/unittest.md) | Python | Unitario |
| [Selenium](frameworks/selenium/selenium.md) | Multi-lenguaje | E2E |
| [Behave](frameworks/behave/behave.md) | Python | BDD |
| [pytest-bdd](frameworks/pytest-bdd/pytest-bdd.md) | Python | BDD |
| [Hypothesis](frameworks/hypothesis/hypothesis.md) | Python | Property-based |
| [mutmut](frameworks/mutmut/mutmut.md) | Python | Mutation |
| [xUnit](frameworks/xunit/xunit.md) | C# | Unitario |
| [NUnit](frameworks/nunit/nunit.md) | C# | Unitario |
| [MSTest](frameworks/mstest/mstest.md) | C# | Unitario |
| [Moq](frameworks/moq/moq.md) | C# | Mocking |
| [ASP.NET Test](frameworks/aspnet-test/aspnet-test.md) | C# | Integración |
| [SpecFlow](frameworks/specflow/specflow.md) | C# | BDD |
| [FsCheck](frameworks/fscheck/fscheck.md) | C# | Property-based |
| [Stryker.NET](frameworks/stryker-net/stryker-net.md) | C# | Mutation |
| [testing (std)](frameworks/go-testing/go-testing.md) | Go | Unitario |
| [testify](frameworks/testify/testify.md) | Go | Unitario |
| [httptest](frameworks/httptest/httptest.md) | Go | API/Integración |
| [Godog](frameworks/godog/godog.md) | Go | BDD |
| [Rapid](frameworks/rapid/rapid.md) | Go | Property-based |
| [go-mutesting](frameworks/go-mutesting/go-mutesting.md) | Go | Mutation |
| [#[test]](frameworks/rust-test/rust-test.md) | Rust | Unitario |
| [rstest](frameworks/rstest/rstest.md) | Rust | Unitario |
| [cucumber-rust](frameworks/cucumber-rust/cucumber-rust.md) | Rust | BDD |
| [proptest](frameworks/proptest/proptest.md) | Rust | Property-based |
| [cargo-mutants](frameworks/cargo-mutants/cargo-mutants.md) | Rust | Mutation |
| [PHPUnit](frameworks/phpunit/phpunit.md) | PHP | Unitario |
| [Pest](frameworks/pest/pest.md) | PHP | Unitario |
| [Laravel Test](frameworks/laravel-test/laravel-test.md) | PHP | Integración |
| [Codeception](frameworks/codeception/codeception.md) | PHP | E2E |
| [Behat](frameworks/behat/behat.md) | PHP | BDD |
| [Eris](frameworks/eris/eris.md) | PHP | Property-based |
| [Infection](frameworks/infection/infection.md) | PHP | Mutation |
| [RSpec](frameworks/rspec/rspec.md) | Ruby | Unitario |
| [Minitest](frameworks/minitest/minitest.md) | Ruby | Unitario |
| [Capybara](frameworks/capybara/capybara.md) | Ruby | E2E |
| [Turnip](frameworks/turnip/turnip.md) | Ruby | BDD |
| [Rantly](frameworks/rantly/rantly.md) | Ruby | Property-based |
| [Mutant](frameworks/mutant/mutant.md) | Ruby | Mutation |
| [GoogleTest](frameworks/googletest/googletest.md) | C/C++ | Unitario |
| [Catch2](frameworks/catch2/catch2.md) | C/C++ | Unitario |
| [CppUTest](frameworks/cpputest/cpputest.md) | C/C++ | Unitario |
| [CTest](frameworks/ctest/ctest.md) | C/C++ | Runner |
| [Cucumber-cpp](frameworks/cucumber-cpp/cucumber-cpp.md) | C/C++ | BDD |
| [RapidCheck](frameworks/rapidcheck/rapidcheck.md) | C/C++ | Property-based |
| [Mull](frameworks/mull/mull.md) | C/C++ | Mutation |
| [kotlin.test](frameworks/kotlin-test/kotlin-test.md) | Kotlin | Unitario |
| [MockK](frameworks/mockk/mockk.md) | Kotlin | Mocking |
| [Ktor test](frameworks/ktor-test/ktor-test.md) | Kotlin | Integración |
| [Compose UI Test](frameworks/compose-ui-test/compose-ui-test.md) | Kotlin | UI |
| [Kotest](frameworks/kotest/kotest.md) | Kotlin | Unitario |
| [XCTest](frameworks/xctest/xctest.md) | Swift | Unitario |
| [Swift Testing](frameworks/swift-testing/swift-testing.md) | Swift | Unitario |
| [XCUITest](frameworks/xcuitest/xcuitest.md) | Swift | UI/E2E |
| [Quick](frameworks/quick/quick.md) | Swift | BDD |
| [SwiftCheck](frameworks/swiftcheck/swiftcheck.md) | Swift | Property-based |

## Índice de herramientas

| Herramienta | Lenguaje | Tipo |
|---|---|---|
| [ArchUnit](herramientas/archunit/archunit.md) | Java | Arquitectura |
| [ESLint](herramientas/eslint/eslint.md) | JavaScript/TypeScript | Linter |
| [Storybook](herramientas/storybook/storybook.md) | JavaScript/TypeScript | UI |
| [requests](herramientas/requests/requests.md) | Python | HTTP client |
| [mypy](herramientas/mypy/mypy.md) | Python | Chequeo de tipos |
| [Ruff](herramientas/ruff/ruff.md) | Python | Linter |
| [Roslyn analyzers](herramientas/roslyn-analyzers/roslyn-analyzers.md) | C# | Análisis estático |
| [go vet](herramientas/go-vet/go-vet.md) | Go | Análisis estático |
| [staticcheck](herramientas/staticcheck/staticcheck.md) | Go | Análisis estático |
| [reqwest](herramientas/reqwest/reqwest.md) | Rust | HTTP client |
| [WireMock (Rust)](herramientas/wiremock/wiremock.md) | Rust | Mock server |
| [Clippy](herramientas/clippy/clippy.md) | Rust | Linter |
| [cargo-fuzz](herramientas/cargo-fuzz/cargo-fuzz.md) | Rust | Fuzzing |
| [PHPStan](herramientas/phpstan/phpstan.md) | PHP | Análisis estático |
| [Psalm](herramientas/psalm/psalm.md) | PHP | Análisis estático |
| [RuboCop](herramientas/rubocop/rubocop.md) | Ruby | Linter |
| [clang-tidy](herramientas/clang-tidy/clang-tidy.md) | C/C++ | Linter |
| [AFL](herramientas/afl/afl.md) | C/C++ | Fuzzing |
| [detekt](herramientas/detekt/detekt.md) | Kotlin | Linter |
| [SwiftLint](herramientas/swiftlint/swiftlint.md) | Swift | Linter |
