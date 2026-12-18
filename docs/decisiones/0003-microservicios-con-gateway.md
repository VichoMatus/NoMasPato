# 0003 — Microservicios detrás de un API Gateway

- **Fecha:** 2026-12-18
- **Estado:** Propuesta

## Contexto

El documento de requisitos (v0.1, sección 5) recomendaba un monolito modular con un worker aparte, y dejó la arquitectura como decisión pendiente (D2). El equipo ya construyó un proyecto de microservicios con Go y quiere seguir ese camino: le da práctica con despliegues independientes, mensajería y contenedores.

El riesgo principal de los microservicios en una app de finanzas es la consistencia: un gasto compartido cambia el saldo, crea el movimiento y crea la deuda a la vez. Si esos datos quedan en servicios distintos, un fallo a mitad de camino deja un saldo descuadrado.

## Opciones consideradas

1. **Monolito modular con worker (propuesta del documento):** una transacción cubre todo y cuesta menos de hostear, pero no es lo que el equipo quiere practicar.
2. **Un microservicio por módulo del documento (unos 9):** límites muy finos, pero cuentas, movimientos y deudas quedan separados y hacen falta sagas para cada gasto compartido. Más contenedores y más costo.
3. **Pocos microservicios cortados por dueño de los datos, detrás de un gateway:** lo que cambia junto en una transacción vive en el mismo servicio. Son menos piezas y no hace falta coordinar transacciones entre servicios.

## Decisión

Se elige la opción 3: un **API Gateway** y **cuatro servicios**.

| Servicio | Responsabilidad | Requisitos | Tablas |
| --- | --- | --- | --- |
| **API Gateway** | Única entrada del frontend. Verifica la sesión, aplica límites de uso por usuario y reenvía cada petición a su servicio. | — | ninguna |
| **Identidad** | Login con Google, sesiones, perfil, exportar y eliminar la cuenta. | RF-01 a RF-07 | `usuarios` |
| **Finanzas** | Cuentas, tarjetas, ahorro, categorías, movimientos, deudas, abonos, sobres, juntas, metas, proyecciones y el cálculo de la plata libre. | RF-08 a RF-31, RF-37, RF-38, RF-41, RF-42, RF-44 a RF-48, RF-51 a RF-53 | el resto del modelo, salvo las dos de abajo |
| **Recurrentes y avisos** | Pagos recurrentes, calendario, el cobro programado diario y el envío de correos. | RF-32 a RF-36 | `recurrentes` |
| **IA** | Registro por texto, chat, resumen semanal, límites de uso y lectura de cartolas (con un proceso aparte que toma trabajos de la cola). Es el único servicio que conoce la API key de Gemini. | RF-39, RF-40, RF-43, RF-49, RF-50 | `uso_ia` |

El **panel principal** (RF-29 a RF-31) no es un servicio: el frontend lo arma con los datos que entrega Finanzas.

Reglas entre servicios:

1. El frontend habla solo con el gateway.
2. Cada servicio es dueño de sus tablas, en su propio esquema de PostgreSQL. Ningún servicio lee ni escribe las tablas de otro: usa su API o un evento.
3. Las llamadas que necesitan respuesta inmediata van por HTTP. Lo que puede esperar va por eventos en la cola (por ejemplo, "movimientos extraídos de una cartola" o "cobro recurrente del día").
4. IA nunca crea movimientos confirmados: lo que extrae entra a Finanzas como pendiente, a través de su API (RN-21).
5. Si una operación nueva necesitara cambiar datos de dos servicios a la vez, primero se revisa si el límite entre servicios está bien puesto, antes de agregar una saga.

## Consecuencias

- Reemplaza la recomendación de la sección 5 del documento de requisitos y cierra la decisión D2. La sección 5 del documento queda desactualizada hasta su próxima versión.
- Las tareas de la Fase 0 suman piezas: el gateway, la cola, Docker Compose para levantar todo en local y un hosting que soporte varios contenedores.
- Finanzas concentra la mayor parte de la lógica y del trabajo. Si algún día crece demasiado, proyecciones y metas son lo primero que se puede extraer, como servicio de solo lectura.
- Los errores se reparten entre servicios: cada petición lleva un identificador que el gateway genera y todos los servicios escriben en sus logs.
- El stack para construir esto está en [0004](0004-stack.md).
