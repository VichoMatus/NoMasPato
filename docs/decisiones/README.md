# Registros de decisiones

Un registro de decisión deja por escrito una elección importante del proyecto: qué problema había, qué alternativas se compararon, qué se eligió y qué implica. Sirve para que nadie tenga que adivinar por qué algo es como es, ni repetir una discusión ya resuelta.

## Cuándo escribir uno

Cuando se elige entre dos o más alternativas razonables y la elección afecta a más de una tarea: el stack, una dependencia, una herramienta del equipo, la forma de calcular algo central.

Un cambio sin alternativas reales va solo en la [bitácora](../bitacora.md).

## Cómo se escribe

- Archivo `NNNN-titulo-corto.md`, con el número siguiente al último (`0003`, `0004`…).
- Los registros no se reescriben. Si una decisión cambia, se crea uno nuevo que la reemplaza y se marca el antiguo como "Reemplazada por NNNN".
- Agrega el registro a la tabla de abajo y a [docs/README.md](../README.md).

## Registros

| Número | Decisión | Estado |
| --- | --- | --- |
| [0001](0001-tareas-en-linear.md) | Tareas en Linear conectado a GitHub | Aceptada |
| [0002](0002-flujo-pr-y-squash.md) | `main` protegida, todo por PR y merge squash | Aceptada |
| [0003](0003-microservicios-con-gateway.md) | Microservicios detrás de un API Gateway | Propuesta |
| [0004](0004-stack.md) | Stack: Go en los servicios y React + Vite en el frontend | Propuesta |

## Plantilla

```markdown
# NNNN — Título de la decisión

- **Fecha:** AAAA-MM-DD
- **Estado:** Propuesta | Aceptada | Reemplazada por NNNN

## Contexto

Qué problema o necesidad obliga a decidir.

## Opciones consideradas

1. **Opción A:** a favor / en contra.
2. **Opción B:** a favor / en contra.

## Decisión

Qué se eligió y por qué.

## Consecuencias

Qué cambia, qué se gana y qué se pierde o queda pendiente.
```
