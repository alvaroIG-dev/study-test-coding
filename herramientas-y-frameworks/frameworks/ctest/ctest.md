# CTest

**Tipo:** Framework — runner de tests (CMake)
**Lenguaje:** C / C++ (y cualquier proyecto CMake)
**Referencia oficial:** [cmake.org — CTest](https://cmake.org/cmake/help/latest/manual/ctest.1.html)

## Qué es

Herramienta de ejecución de tests integrada con CMake. Orquesta la ejecución de tests definidos con `add_test()` (GoogleTest, Catch2, scripts, etc.) y genera reportes.

## Características

- `add_test()` y `enable_testing()` en CMake.
- `ctest` para ejecutar, filtrar y paralelizar (`-j`).
- Integración con CDash para dashboards de resultados.
- Soporta etiquetas (`-L`) y expresiones regulares (`-R`).
- No es un framework de aserciones: delega en GoogleTest, Catch2, etc.

## Ejemplo básico

```cmake
# CMakeLists.txt
enable_testing()
add_executable(tests test.cpp)
add_test(NAME calculadora COMMAND tests)
```

```bash
ctest --output-on-failure -j4
```

## Enlaces

- Documentación: https://cmake.org/cmake/help/latest/manual/ctest.1.html
