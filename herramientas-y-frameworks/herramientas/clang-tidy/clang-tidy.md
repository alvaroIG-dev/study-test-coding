# clang-tidy

**Tipo:** Herramienta — linter (análisis estático)
**Lenguaje:** C / C++
**Referencia oficial:** [clang.llvm.org — clang-tidy](https://clang.llvm.org/extra/clang-tidy/)

## Qué es

Linter y herramienta de refactorización basada en Clang/LLVM. Detecta errores, malas prácticas y problemas de estilo en C y C++, con correcciones automáticas.

## Características

- Cientos de *checks* (bugprone, modernize, readability, performance).
- Corrección automática con `clang-tidy --fix`.
- Integración con CMake (`CMAKE_CXX_CLANG_TIDY`).
- Análisis con comprensión real del código (AST).
- Soporte de configuración en `.clang-tidy`.

## Ejemplo básico

```bash
clang-tidy archivo.cpp -checks=bugprone-*,modernize-* --fix
```

```yaml
# .clang-tidy
Checks: 'bugprone-*,modernize-*,readability-*'
```

## Enlaces

- Documentación: https://clang.llvm.org/extra/clang-tidy/
