# Mull

**Tipo:** Framework — mutation testing
**Lenguaje:** C / C++
**Referencia oficial:** [mull.readthedocs.io](https://mull.readthedocs.io/)

## Qué es

Framework de *mutation testing* para C y C++ basado en LLVM. Introduce **mutaciones** a nivel de LLVM IR y ejecuta tus tests para comprobar cuántos mutantes detecta la suite.

## Características

- Mutaciones a nivel de IR (operadores, condiciones, etc.).
- Informe de mutantes supervivientes.
- Integración con GoogleTest y otros.
- Basado en LLVM/Clang.
- Útil para evaluar la efectividad de los tests C/C++.

## Ejemplo básico

```bash
# instalar (requiere LLVM)
# ejecutar
mull-cxx -test-framework=GoogleTest ./tests
```

## Enlaces

- Documentación: https://mull.readthedocs.io/en/latest/
