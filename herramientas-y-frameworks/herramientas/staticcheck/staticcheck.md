# staticcheck

**Tipo:** Herramienta — análisis estático
**Lenguaje:** Go
**Referencia oficial:** [staticcheck.dev](https://staticcheck.dev/)

## Qué es

Linter avanzado de Go que detecta bugs, simplificaciones y problemas de estilo más allá de `go vet`. Es la herramienta de análisis estático de referencia en Go.

## Características

- Detección de bugs reales y código muerto.
- Simplificaciones idiomáticas (SA, S, ST, QF).
- Integración con CI y editores.
- Más profundo que `go vet`.
- Chequeos agrupados por categoría.

## Ejemplo básico

```bash
go install honnef.co/go/tools/cmd/staticcheck@latest

staticcheck ./...
staticcheck -checks=all ./...
```

## Enlaces

- Documentación: https://staticcheck.dev/docs/
