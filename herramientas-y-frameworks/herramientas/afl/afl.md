# AFL (American Fuzzy Lop)

**Tipo:** Herramienta — fuzzing
**Lenguaje:** C / C++ (y cualquier binario)
**Referencia oficial:** [github.com/google/AFL](https://github.com/google/AFL)

## Qué es

Fuzzer clásico de *coverage-guided fuzzing*. Instrumenta el programa para guiar la generación de entradas aleatorias hacia nuevas rutas de código, descubriendo crashes y bugs.

## Características

- Fuzzing guiado por cobertura (coverage-guided).
- Detección de crashes y hangs.
- Minimización de corpus y de casos.
- Modos: instrumentado (afl-gcc) o QEMU (afl-fuzz -Q).
- Sucesores: AFL++ (comunidad) y libFuzzer.

## Ejemplo básico

```bash
# compilar con instrumentación
afl-gcc -o programa programa.c

# crear corpus inicial
mkdir in
echo "test" > in/seed

# fuzzing
afl-fuzz -i in -o out -- ./programa @@
```

## Enlaces

- Documentación: https://github.com/google/AFL#readme
