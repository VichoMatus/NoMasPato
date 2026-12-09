# Instrucciones para agentes de IA

Este archivo vale para cualquier agente que trabaje en el repo. Las reglas de ramas, PR y commits están en [CONTRIBUTING.md](CONTRIBUTING.md); aquí solo va lo que cambia cómo trabajas tú.

## El proyecto

NoMasPato es una app web de finanzas personales: cuentas, tarjetas, deudas, juntas, suscripciones, ahorro y proyecciones en un dashboard, con un asistente de IA (Gemini). Su número central es la **plata libre**: lo que es realmente del usuario después de descontar plata ajena, deudas y cobros pendientes del mes. Detalle en [docs/concepto.md](docs/concepto.md).

Etapa actual: solo documentación y configuración del repo. **No hay stack definido.** Antes de agregar un framework, lenguaje o dependencia, consulta al humano y registra la decisión en [docs/decisiones/](docs/decisiones/README.md).

## Antes de empezar

1. Lee las últimas 3-5 entradas de [docs/bitacora.md](docs/bitacora.md) para saber qué se hizo y qué quedó pendiente.
2. Crea una rama desde `main` actualizado con el formato de [CONTRIBUTING.md](CONTRIBUTING.md#1-flujo-de-trabajo).

## Mientras trabajas

- Cambia solo lo que pide la tarea. Si ves otra cosa que arreglar, anótala en "Pendiente" de tu entrada de bitácora.
- Usa siempre datos de prueba inventados (montos, comercios, bancos y nombres ficticios).
- Ante una duda de producto (cómo se calcula algo, qué ve el usuario), pregunta al humano en vez de suponer.
- Toca `.github/`, `.gitignore` o `AGENTS.md` solo si la tarea lo pide explícitamente.
- Ubica cada documento según [docs/README.md](docs/README.md#dónde-va-cada-cosa).

## Guardrails

- Los secretos (API key de Gemini, tokens, contraseñas) viven solo en variables de entorno. Nunca los escribas en código, commits, logs, PRs ni bitácora; en ejemplos usa marcadores como `GEMINI_API_KEY=tu-clave-aqui`.
- Mantén los datos financieros reales (cartolas, números de cuenta o de tarjeta, RUT) fuera del repo y fuera de los prompts. Si el humano te los entrega, pide una versión inventada.
- Todo entra por PR hacia `main`. Sin force push, sin push directo y sin reescribir historial publicado.
- Si detectas un posible secreto filtrado: detente, avisa al humano indicando dónde está y pídele que lo revoque en el servicio que lo emitió. No intentes borrarlo del historial por tu cuenta.

## Al terminar

La tarea está lista cuando se cumple todo esto:

- [ ] El PR tiene título `tipo: descripción` (tipos en [CONTRIBUTING.md](CONTRIBUTING.md#3-títulos-de-pr-y-commits)) y la plantilla completa.
- [ ] Los checks del PR están en verde.
- [ ] Hay una entrada nueva al inicio de [docs/bitacora.md](docs/bitacora.md), con el formato que indica ese archivo.
- [ ] Si se eligió entre alternativas, hay un registro nuevo en [docs/decisiones/](docs/decisiones/README.md).
- [ ] Si cambió algo que otro agente necesita saber (stack, comandos, estructura), `AGENTS.md` está actualizado.
