# Documentación de NoMasPato

## Documentos

| Documento | Para qué sirve |
| --- | --- |
| [concepto.md](concepto.md) | Qué es la app: la plata libre, los módulos, cómo se registran gastos, el rol de la IA y las fases. |
| [bitacora.md](bitacora.md) | Registro cronológico de lo que se ha hecho, con decisiones y pendientes. |
| [decisiones/](decisiones/README.md) | Registros de decisiones: qué se eligió entre varias alternativas y por qué. |
| [decisiones/0001-tareas-en-linear.md](decisiones/0001-tareas-en-linear.md) | Por qué las tareas viven en Linear y no en GitHub Projects. |
| [decisiones/0002-flujo-pr-y-squash.md](decisiones/0002-flujo-pr-y-squash.md) | Por qué todo entra por PR y se hace merge con squash. |
| [decisiones/0003-microservicios-con-gateway.md](decisiones/0003-microservicios-con-gateway.md) | Por qué la app se divide en cuatro servicios detrás de un gateway, y qué hace cada uno. |
| [decisiones/0004-stack.md](decisiones/0004-stack.md) | Con qué se construye cada pieza: Go, React + Vite, PostgreSQL, Redis, Gemini y login con Google. |

Fuera de esta carpeta: [README.md](../README.md) (presentación del repo), [CONTRIBUTING.md](../CONTRIBUTING.md) (cómo contribuir) y [AGENTS.md](../AGENTS.md) (instrucciones para agentes de IA).

## Dónde va cada cosa

| Si quieres registrar… | Va en… |
| --- | --- |
| Un cambio que hiciste | Una entrada nueva en [bitacora.md](bitacora.md). |
| Una decisión en la que se compararon alternativas | Un registro nuevo en [decisiones/](decisiones/README.md). |
| Cómo funciona una parte de la app | Un documento nuevo en `docs/`, agregado a la tabla de arriba. |
| Reglas de trabajo del equipo | [CONTRIBUTING.md](../CONTRIBUTING.md); si son solo para agentes, [AGENTS.md](../AGENTS.md). |
