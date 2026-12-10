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
- `users`, `characters`, `action_receipts`, `adventures` y `adventure_versions` tienen responsabilidades independientes.
- `action_receipts` es una colección dedicada, aprobada como refinamiento de DA-003 para idempotencia y recuperación de resultados; no constituye una nueva DA.
- Estado de sesión, eventos generados y recibo de una acción aceptada se confirman atómicamente en una misma transacción.
- La concurrencia usa revisión esperada; la sesión se actualiza condicionalmente.
- Cada acción aceptada tiene un `actionId` único dentro de la sesión. El mismo ID y payload recupera el resultado original; payload distinto se rechaza.
- Una acción duplicada aceptada no vuelve a resolver reglas, generar tiradas, causar daño, conceder recompensas ni modificar estado. La autorización precede a la lectura/devolución del recibo.
- Un replay válido se busca antes de rechazar una revisión esperada antigua; se recupera el resultado original aunque la sesión ya avance.
- Los duplicados concurrentes producen como máximo una ejecución aceptada y una respuesta perdida no impide recuperar un resultado confirmado.

MongoDB se despliega en topología compatible con transacciones en entornos que ejecuten estos flujos.

## Alternativas consideradas

DA-003 etiqueta una alternativa «C» sin explicar su contenido. No se atribuye aquí significado a esa etiqueta. Alternativas generales contrastadas: embutir todo el historial, reconstruir exclusivamente desde event sourcing o persistir sin transacción. No se presentan como decisiones previas del Product Owner.

## Justificación

El snapshot facilita reanudación, el historial separado limita crecimiento del documento, y el recibo dedicado permite recuperar idempotentemente una respuesta con control de acceso. La transacción garantiza consistencia entre estado actual, acontecimientos y resultado recuperable.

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
- La coordinación de duplicados en curso y la resolución de un resultado de commit incierto requieren un protocolo técnico explícito.

## Restricciones

- Confirmar éxito solo después de commit.
- No aceptar `ownerId` del cliente como autorización.
- Verificar autorización y propiedad de sesión antes de consultar/devolver un recibo.
- Repetir `actionId` confirmado con mismo fingerprint devuelve el resultado original sin ejecutar reglas, independientemente de que su revisión original sea anterior a la vigente.
- Reutilizar ID con payload distinto se rechaza.
- Revisión obsoleta de una acción nueva no sobreescribe estado; no confundir ese conflicto con replay de acción ya aceptada.
- Persistir estado, eventos y recibo de la acción aceptada en una sola transacción.
- El azar de una invocación se conserva durante reintentos internos de transacción.
- No aplicar TTL automático a `action_receipts` durante el MVP.
- No implementar Event Sourcing completo por esta decisión.

## Riesgos

- Una retención insuficiente de recibos puede permitir repetición tardía; no hay expiración TTL automática aprobada para el MVP.
- Reintentos de callback pueden generar resultados de azar distintos si se calcula dentro de cada ejecución.
- Falla de transacción y pérdida de respuesta pueden confundirse con fallo de acción.
- Consultas sin filtro de propietario generan IDOR.
- Duplicados simultáneos podrían resolver reglas antes de competir por el índice; hace falta coordinar la evaluación antes de generar azar.

Mitigación propuesta: índice único por sesión y `actionId`, fingerprint, resultado visible recuperable, autorización previa y coordinación de duplicados. Probar concurrencia, transacciones y recuperación de outcomes inciertos.

## Decisiones de detalle pendientes

El esquema del recibo, índice físico exacto, codificación del fingerprint/resultado, coordinación o lease de duplicados, tratamiento de retries y commit incierto, retención, límites, backups, topología y despliegue son propuestas de implementación pendientes. No configurar TTL automático durante el MVP; una política futura debe aprobarse y preservar la recuperabilidad de acciones aceptadas.

## Trazabilidad

- **RF:** RF-SES-01 a RF-SES-04, RF-CHR-01 a RF-CHR-04, RT-01 y RT-06.
- **DF:** DF-003, DF-004, DF-010 y DF-011.
- **DA:** DA-003; se integra con DA-004 y DA-006.
