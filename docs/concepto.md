# Concepto de NoMasPato

NoMasPato es una app web de finanzas personales para cualquier persona. Junta en un solo dashboard las cuentas, tarjetas de crédito, deudas, juntas, suscripciones, ahorro y proyecciones, con un asistente de IA que ayuda a registrar gastos y a entender el mes.

## La plata libre

Es el número central de la app: cuánta plata es **realmente** del usuario hoy. Se calcula como el saldo disponible menos:

- **Plata ajena guardada:** dinero que el usuario tiene pero no es suyo (por ejemplo, lo que juntó para un regalo grupal o lo que le pasaron para pagar algo).
- **Deudas:** lo que debe a personas o instituciones.
- **Cobros pendientes del mes:** cuotas, facturación de tarjetas, cuentas y suscripciones que todavía no se pagan.

Un saldo alto puede esconder una plata libre baja; la app muestra esa diferencia.

## Registro y configuración

El usuario crea una cuenta con login y luego configura sus finanzas:

- **Cuentas:** cuenta corriente, vista, efectivo, etc., con su saldo.
- **Tarjetas de crédito:** puede tener varias, cada una con día de facturación, día de vencimiento y costo de mantención.
- **Ahorro:** cada instrumento con su rendimiento anual, para proyectar cuánto crece.

## Módulos

| Módulo | Qué hace |
| --- | --- |
| Cuentas | Saldos de cada cuenta y su total. |
| Movimientos | Ingresos y gastos, con categoría y cuenta o tarjeta. |
| Tarjetas | Cupo usado, compras en cuotas, próxima facturación y vencimiento. |
| Deudas | Lo que el usuario debe y lo que le deben. |
| Juntas | Plata que se reúne entre varias personas para un fin común. |
| Cuentas y suscripciones | Pagos recurrentes (luz, internet, streaming) y cuándo se cobran. |
| Ahorro y metas | Instrumentos de ahorro, su rendimiento y el avance hacia metas. |
| Proyecciones | Cómo se verá la plata libre en las próximas semanas o meses. |

## Formas de registrar gastos

1. **Manual:** el usuario llena un formulario.
2. **Texto a la IA:** el usuario escribe algo como "gasté 8 mil en almuerzo con la tarjeta" y la IA lo convierte en un movimiento.
3. **Cartola:** el usuario sube una cartola de su banco y la IA extrae los movimientos.

En las formas 2 y 3, los movimientos quedan **pendientes de confirmar**: el usuario los revisa y aprueba antes de que cuenten en los saldos.

## El rol de la IA (Gemini)

**La app calcula y la IA explica.** Todos los montos (saldos, plata libre, cuotas, rendimientos, proyecciones) los calcula la app con reglas fijas. Gemini se usa para interpretar texto y cartolas, sugerir categorías y explicar en palabras simples qué está pasando con la plata del usuario. La IA nunca es la fuente de un número.

## Fases

| Fase | Contenido |
| --- | --- |
| 1 | Registro con login, configuración de cuentas y dashboard con la plata libre. |
| 2 | Pagos recurrentes, compras en cuotas y rendimiento del ahorro. |
| 3 | Registro de gastos con IA (texto y cartola). |
| 4 | Juntas, chat con el asistente y proyecciones. |
