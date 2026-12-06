# go-mutesting

**Tipo:** Framework — mutation testing
**Lenguaje:** Go
**Referencia oficial:** [github.com/zimmski/go-mutesting](https://github.com/zimmski/go-mutesting)

## Qué es

Herramienta de *mutation testing* para Go. Introduce **mutaciones** en el código (operadores, ramas, valores) y ejecuta `go test` para comprobar cuántos mutantes detecta la suite.

## Características

- Mutadores para operadores aritméticos, condicionales y más.
- Informe con el número de mutantes supervivientes.
- Selección de archivos/paquetes a mutar.
- Integración con `go test`.
- Útil para evaluar la efectividad de la cobertura.

## Ejemplo básico

```bash
go install github.com/zimmski/go-mutesting/cmd/go-mutesting@latest

# ejecutar sobre el paquete actual
go-mutesting .

# con informe en HTML
go-mutesting --report-html report.html .
```

## Enlaces

- Documentación: https://github.com/zimmski/go-mutesting#readme
