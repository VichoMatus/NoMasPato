# Cómo contribuir a NoMasPato

## 1. Flujo de trabajo

1. Toma una tarea en Linear y asígnatela.
2. Crea una rama desde `main` con el código de la tarea en el nombre:

   ```
   tipo/CODIGO-descripcion-corta
   ```

   Ejemplos: `feat/NMP-12-login`, `fix/NMP-30-saldo-negativo`.
   Con el código en el nombre, Linear enlaza la rama y el PR solo, y mueve la tarea cuando se hace merge.
3. Haz commits pequeños y con sentido.
4. Abre un Pull Request hacia `main` y completa la plantilla.
5. Espera la aprobación de otro integrante y que los checks estén en verde.
6. El merge se hace siempre con **Squash and merge**. La rama se borra sola después.

## 2. Reglas de `main`

- No se puede hacer push directo: todo entra por PR.
- Cada PR necesita al menos 1 aprobación.
- Los checks automáticos tienen que pasar (título del PR y búsqueda de secretos).
- Si alguien sube un cambio nuevo al PR, la aprobación anterior se descarta y hay que volver a revisar.
- No se permite force push ni borrar la rama.

## 3. Títulos de PR y commits

Formato: `tipo: descripción en minúscula`

| Tipo | Cuándo usarlo |
| --- | --- |
| `feat` | Funcionalidad nueva |
| `fix` | Corrección de un error |
| `docs` | Solo documentación |
| `style` | Formato, sin cambiar lógica |
| `refactor` | Cambio de código que no agrega ni corrige nada |
| `test` | Tests |
| `chore` | Configuración, dependencias, tareas varias |
| `ci` | Workflows de GitHub Actions |

Ejemplo: `feat: configuración de tarjetas de crédito en el registro`

Como el merge es squash, el título del PR queda como el commit final en `main`. Por eso es el que se revisa automáticamente.

## 4. Lo que nunca se sube

- Archivos `.env` de cualquier tipo, API keys (incluida la de Gemini), tokens o contraseñas.
- Claves y certificados (`.pem`, `.key`, etc.).
- Cartolas, estados de cuenta o cualquier dato financiero real, tuyo o de otra persona.
- Bases de datos locales y respaldos.

El `.gitignore` ya bloquea estos archivos, y GitHub rechaza el push si detecta una clave. Además, cada PR pasa por una búsqueda de secretos.

**Si subiste una clave por error:** avisa al tiro y **revócala** en el servicio que la emitió (Google AI Studio, etc.). Borrarla del repo no basta: queda en el historial.

## 5. Datos de prueba

Usa solo datos inventados. Si necesitas una cartola de ejemplo, créala a mano con montos y comercios ficticios.
