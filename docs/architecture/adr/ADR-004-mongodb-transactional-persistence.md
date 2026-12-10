# ADR-004: Persistencia híbrida MongoDB con atomicidad transaccional

- **Estado:** Aceptado
- **DA relacionada:** DA-003
- **Fecha:** 2026-12-10

## Contexto

Las sesiones necesitan recuperar estado confirmado, conservar un diario y evitar que una acción duplicada repita tiradas, recompensas o efectos. Un historial ilimitado embebido haría crecer indefinidamente el documento de sesión.

## Decisión

Se acepta persistencia MongoDB híbrida:

- `game_sessions` mantiene snapshot actual acotado y revisión.
- `game_events` conserva historial separado y paginado.
- `users`, `characters`, `adventures` y `adventure_versions` tienen responsabilidades independientes.
- El cambio de estado y el registro de acontecimientos se confirman en una transacción.
- La concurrencia usa revisión esperada; la sesión se actualiza condicionalmente.
- La operación aceptada debe ser idempotente y recuperar un resultado confirmado tras pérdida de respuesta.

MongoDB se despliega en topología compatible con transacciones en entornos que ejecuten estos flujos.

## Alternativas consideradas

DA-003 etiqueta una alternativa «C» sin explicar su contenido. No se atribuye aquí significado a esa etiqueta. Alternativas generales contrastadas: embutir todo el historial, reconstruir exclusivamente desde event sourcing o persistir sin transacción. No se presentan como decisiones previas del Product Owner.

## Justificación

El snapshot facilita reanudación, el historial separado limita crecimiento del documento y la transacción garantiza consistencia entre resultado actual y acontecimientos.

## Consecuencias positivas

- Recuperación directa del último estado confirmado.
- Diario paginable sin hacer crecer indefinidamente la sesión.
- No quedan eventos de acciones cuyo cambio de estado fue abortado, ni estado confirmado sin su historial transaccional.
- Revisión permite detectar comandos concurrentes obsoletos.

## Consecuencias negativas

- Operación y pruebas requieren topología que soporte transacciones.
- Conflictos, reintentos y respuesta perdida requieren tratamiento deliberado.
- Los documentos embebidos permanecen sujetos a límites de BSON.
- La idempotencia requiere un registro persistente con retención suficiente.

## Restricciones

- Confirmar éxito solo después de commit.
- No aceptar `ownerId` del cliente como autorización.
- Repetir `actionId` confirmado con mismo fingerprint devuelve el recibo sin ejecutar reglas.
- Reutilizar ID con payload distinto se rechaza.
- Revisión obsoleta no sobreescribe estado.
- El azar de una invocación se conserva durante reintentos internos de transacción.
- No implementar Event Sourcing completo por esta decisión.

## Riesgos

- Un recibo eliminado demasiado pronto puede permitir repetición tardía.
- Reintentos de callback pueden generar resultados de azar distintos si se calcula dentro de cada ejecución.
- Falla de transacción y pérdida de respuesta pueden confundirse con fallo de acción.
- Consultas sin filtro de propietario generan IDOR.

Mitigación recomendada: índice único persistente por sesión y `actionId`, fingerprint, respuesta reproducible y pruebas de concurrencia/recuperación. La opción de colección `action_receipts` frente a un envelope en `game_events` sigue pendiente.

## Decisiones de detalle pendientes

Esquemas, índices exactos, ubicación del recibo, retención, política de reintentos, límites, backups, topología y despliegue. La idempotencia debe probarse con las garantías de persistencia reales.

## Trazabilidad

- **RF:** RF-SES-01 a RF-SES-04, RF-CHR-01 a RF-CHR-04, RT-01 y RT-06.
- **DF:** DF-003, DF-004, DF-010 y DF-011.
- **DA:** DA-003; se integra con DA-004 y DA-006.
