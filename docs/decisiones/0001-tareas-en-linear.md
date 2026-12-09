# 0001 — Tareas en Linear conectado a GitHub

- **Fecha:** 2026-12-09
- **Estado:** Aceptada

## Contexto

El equipo necesita un lugar para planificar y seguir las tareas, enlazado con las ramas y PR de GitHub. Si las tareas viven en dos lugares, se desincronizan y nadie sabe cuál es la versión correcta.

## Opciones consideradas

1. **GitHub Projects con issues:** todo en un solo sitio y sin otra herramienta, pero el manejo de ciclos y prioridades es más limitado.
2. **Linear conectado a GitHub:** mejor para planificar, y con la integración la tarea se enlaza a la rama y al PR y avanza sola al hacer merge. A cambio, es una herramienta más.

## Decisión

Las tareas se manejan en **Linear**, conectado a GitHub. Cada rama lleva el código de la tarea en el nombre (formato en [CONTRIBUTING.md](../../CONTRIBUTING.md#1-flujo-de-trabajo)) para que Linear la enlace sola. No se usa GitHub Projects, para no duplicar tareas.

## Consecuencias

- El estado de una tarea se ve en Linear; GitHub muestra el código y la revisión.
- Los issues de GitHub quedan solo para reportar errores o proponer ideas (ver `.github/ISSUE_TEMPLATE/config.yml`).
- Una rama sin código de tarea no queda enlazada y hay que moverla a mano en Linear.
