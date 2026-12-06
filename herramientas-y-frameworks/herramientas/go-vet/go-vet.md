# go vet

**Tipo:** Herramienta — análisis estático (biblioteca estándar)
**Lenguaje:** Go
**Referencia oficial:** [pkg.go.dev/cmd/vet](https://pkg.go.dev/cmd/vet)

## Qué es

Comando de la biblioteca estándar de Go que examina el código y detecta construcciones sospechosas que el compilador no reporta (printf incorrecto, struct tags, copias de locks, etc.).

## Características

- Integrado en `go test` (se ejecuta automáticamente).
- Detecta errores de formato en `fmt.Printf`.
- Comprueba struct tags y `unsafe` usos.
- Análisis rápido, sin ejecutar el código.
- Complemento del compilador y de staticcheck.

## Ejemplo básico

```bash
go vet ./...       # analiza todos los paquetes

# algunos checks
go vet -printf ./...
go vet -structtag ./...
```

## Enlaces

- Documentación: https://pkg.go.dev/cmd/vet
