# Bitácora

Registro de lo que se ha hecho en el proyecto, para que cualquiera (persona o agente) sepa en qué está y qué falta.

## Reglas

- Las entradas nuevas van **arriba**, justo debajo de la línea `---`.
- Escribe para alguien que no vio el trabajo: qué cambió y por qué, sin depender de la conversación donde se hizo.
- Nada de secretos ni datos financieros reales.
- Las entradas antiguas no se editan. Si algo cambió, se explica en una entrada nueva.

## Formato de cada entrada

```markdown
## AAAA-MM-DD — Título corto

- **Autor:** Nombre (o "IA, a pedido de Nombre")
- **PR o tarea:** título del PR o código de Linear

**Qué se hizo**
- 1 a 4 puntos.

**Decisiones y por qué**
- Qué se eligió y la razón. Si hubo alternativas, enlaza el registro en `decisiones/`.

**Pendiente**
- Lo que quedó por hacer o lo que se vio y no se tocó.
```

---

## 2026-12-09 — Instrucciones para agentes, bitácora y carpeta docs

- **Autor:** IA, a pedido de Vicente Matus
- **PR o tarea:** `docs: instrucciones para agentes, bitácora y carpeta docs`

**Qué se hizo**
- Se creó `AGENTS.md` con las instrucciones para agentes de IA, y `CLAUDE.md` que solo lo importa.
- Se creó la carpeta `docs/` con un índice, esta bitácora y el resumen del producto (`concepto.md`).
- Se creó `docs/decisiones/` con una plantilla y los dos primeros registros: tareas en Linear y flujo de PR con squash.

**Decisiones y por qué**
- `AGENTS.md` es la fuente única para agentes y `CLAUDE.md` lo importa, para no mantener dos copias.
- Los documentos nuevos enlazan a `CONTRIBUTING.md` en vez de repetir sus reglas, para que no se contradigan con el tiempo.
- Los agentes no hacen push ni abren PR por su cuenta: al terminar resumen qué archivos agregaron o cambiaron y por qué, y esperan la autorización del humano. Así el humano revisa antes de que algo salga del equipo local.

**Pendiente**
- Definir el stack y registrarlo en `docs/decisiones/`; después, agregar a `AGENTS.md` los comandos para instalar, probar y correr la app.

## 2026-12-09 — Configuración inicial del repo

- **Autor:** IA, a pedido de Vicente Matus
- **PR o tarea:** `chore: configuración inicial del repo` y `ci: excluir los PR de Dependabot de la regla del título`

**Qué se hizo**
- Se agregó un `.gitignore` que bloquea archivos `.env`, claves, cartolas y bases de datos locales.
- Se agregaron los checks de PR (título, búsqueda de secretos y archivos prohibidos), las plantillas de PR e issues y `CODEOWNERS`.
- Se activó Dependabot para las acciones de GitHub; ya se aplicaron sus dos primeras actualizaciones.
- Se protegió `main`: todo entra por PR con 1 aprobación, checks en verde y merge solo squash.

**Decisiones y por qué**
- Tareas en Linear en vez de GitHub Projects: ver [0001](decisiones/0001-tareas-en-linear.md).
- PR obligatorio y merge squash: ver [0002](decisiones/0002-flujo-pr-y-squash.md).

**Pendiente**
- Cuando se defina el stack, agregar su ecosistema (npm, pip, etc.) a `.github/dependabot.yml`.
