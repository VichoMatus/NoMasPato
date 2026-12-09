# 0002 — `main` protegida, todo por PR y merge squash

- **Fecha:** 2026-12-09
- **Estado:** Aceptada

## Contexto

Varias personas y agentes de IA van a trabajar en el repo. Hace falta que todo cambio sea revisado antes de llegar a `main`, que se busquen secretos automáticamente (es una app de finanzas) y que el historial se pueda leer sin esfuerzo.

## Opciones consideradas

1. **Push directo a `main`:** rápido, pero sin revisión ni checks antes de que el cambio llegue.
2. **PR con merge commit:** hay revisión, pero el historial guarda cada commit intermedio de cada rama.
3. **PR con merge squash:** hay revisión y cada PR queda como un solo commit en `main`.

## Decisión

`main` está protegida: todo entra por **Pull Request** con **1 aprobación** y los **checks en verde**, y el merge es **solo squash**. El título del PR pasa a ser el mensaje del commit en `main`, por eso un check revisa su formato. El detalle de las reglas está en [CONTRIBUTING.md](../../CONTRIBUTING.md#2-reglas-de-main).

## Consecuencias

- El historial de `main` tiene un commit por PR, con título `tipo: descripción`.
- Los commits dentro de una rama pueden ser informales; lo que importa es el título del PR.
- No se permite force push ni push directo, ni siquiera para correcciones pequeñas.
- Cada PR necesita a otra persona disponible para aprobarlo.
