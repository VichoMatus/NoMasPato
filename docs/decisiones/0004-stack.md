# 0004 — Stack: Go en los servicios y React + Vite en el frontend

- **Fecha:** 2026-12-18
- **Estado:** Propuesta

## Contexto

Con la arquitectura de [0003](0003-microservicios-con-gateway.md) hay que elegir con qué se construye cada pieza: frontend, gateway, servicios, base de datos, login, cola, IA, correo y hosting (tarea NOM-2 en Linear).

Dos condiciones pesan en la elección. Primero, son 5 o 6 procesos que tienen que caber en un hosting gratuito o muy barato, así que cada uno debe consumir poca memoria. Segundo, el equipo ya hizo un proyecto de microservicios con Go y Next.js.

El login es **solo con Google**: no habrá registro con correo y contraseña, así que RF-01 y RF-04 del documento de requisitos salen del alcance.

## Opciones consideradas

Para los servicios:

1. **TypeScript (NestJS):** un solo lenguaje con el frontend y tipos compartidos, pero cada servicio de Node usa 100 MB de RAM o más en reposo.
2. **Go:** cada servicio es un binario de unos 15-20 MB que usa del orden de 10-30 MB de RAM, y el equipo ya lo conoce. A cambio, hay dos lenguajes en el repo y los tipos se comparten mediante un contrato OpenAPI.
3. **Python (FastAPI):** buen soporte para IA, pero consume más memoria que Go y sumaría un lenguaje que el equipo no ha usado en este tipo de proyecto.

Para el frontend:

1. **Next.js:** el equipo ya lo usó, pero su fuerte es el servidor propio (renderizado en servidor, rutas de API), y aquí toda la lógica vive en los servicios Go. Sería un servidor más que alojar sin que aporte.
2. **Astro:** muy rápido para sitios de contenido, porque envía HTML sin JavaScript y solo hidrata "islas" interactivas. Esta app es casi entera interactiva y va detrás del login, así que casi todo terminaría siendo una isla, y compartir estado entre islas (saldo, plata libre, movimientos) obliga a sumar otra librería.
3. **React + Vite:** un sitio estático que habla con el gateway. Es lo más simple de construir y de alojar, y React es el mismo que el equipo usó con Next.

## Decisión

Se elige **Go** para el gateway y los servicios, y **React + Vite** para el frontend.

| Pieza | Elección |
| --- | --- |
| Repositorio | Un solo repo: `services/` con un módulo Go por servicio (unidos con `go.work`) y `web/` para el frontend. |
| Frontend | React + Vite con TypeScript y Tailwind, compilado como sitio estático. Solo interfaz: la lógica de negocio vive en los servicios y el frontend habla únicamente con el gateway. |
| HTTP en Go | `net/http` de la biblioteca estándar con `chi` para rutas y middlewares. |
| Contrato | Una especificación OpenAPI por servicio. `oapi-codegen` genera el código Go y `openapi-typescript` los tipos del frontend. |
| Base de datos | PostgreSQL, un esquema por servicio, con el driver `pgx`. |
| Consultas | `sqlc`: el SQL se escribe a mano y se generan funciones Go con tipos. |
| Migraciones | `goose`, una carpeta de migraciones por servicio. |
| Gateway | Propio en Go: proxy inverso de la biblioteca estándar, verificación de la sesión y límites de uso guardados en Redis. |
| Login | Google OAuth con `golang.org/x/oauth2` y `go-oidc` en Identidad, que emite un token de sesión firmado (`golang-jwt`) en una cookie `HttpOnly`. El gateway solo verifica el token. |
| Cola y tareas programadas | Redis con `asynq`: lectura de cartolas, eventos entre servicios y el cobro diario de recurrentes. |
| IA | SDK oficial de Gemini para Go (`google.golang.org/genai`), solo en el servicio IA. La clave se lee de la variable de entorno `GEMINI_API_KEY`. |
| Correo | Resend, con su SDK para Go, desde Recurrentes y avisos. |
| Montos | Enteros (`int64` en Go, `bigint` en PostgreSQL), en pesos. Nunca números de punto flotante. |
| Pruebas | `go test` con `testcontainers-go` para probar contra un PostgreSQL real; Vitest en el frontend. |
| Calidad | `gofmt` y `golangci-lint` en Go; ESLint y Prettier en el frontend; todo en GitHub Actions (NOM-5). |
| Entorno local | Docker Compose levanta los servicios, PostgreSQL y Redis. Imágenes `distroless` para los servicios. |

## Consecuencias

- **Hosting, pendiente de confirmar:** la dirección es el frontend como sitio estático en Cloudflare Pages o Vercel, y el backend en una máquina virtual con Docker Compose (capa gratuita de Oracle Cloud o créditos del GitHub Student Developer Pack). Hay que revisar precios y límites vigentes antes de crear las cuentas.
- Identidad tiene más código propio que con una librería de login completa, pero al ser solo Google es acotado: no se guardan contraseñas ni hay recuperación por correo.
- RF-01 y RF-04 del documento de requisitos dejan de aplicar; el documento queda desactualizado en ese punto hasta su próxima versión.
- Si cambia un contrato OpenAPI, hay que regenerar el código Go y los tipos del frontend en el mismo PR.
- Cuando exista el proyecto base (NOM-4), `AGENTS.md` debe pasar a describir este stack y los comandos para instalar, probar y correr la app.
