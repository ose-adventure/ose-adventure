# ADR-005: REST para recursos y comandos de acciones de juego

- **Estado:** Aceptado
- **DA relacionada:** DA-004
- **Fecha:** 2026-12-10

## Contexto

El navegador gestiona recursos de usuario y envía acciones que pueden cambiar estado, resolver reglas y revelar información. El backend debe validar autoridad y transiciones.

## Decisión

Se acepta REST bajo `/api/v1` para recursos y un endpoint de comandos por sesión para acciones de juego. El comando usa una unión discriminada con parámetros validados en runtime; incluye un `actionId` para idempotencia y una revisión esperada para concurrencia. El servidor responde con estado visible y acciones autorizadas, nunca con el estado interno completo.

El replay de un `actionId` previamente aceptado devuelve el resultado original asociado a la revisión en que se ejecutó. La búsqueda de un recibo autorizado precede a la comprobación de revisión para acciones nuevas, por lo que un retry válido puede recuperarse aunque su `expectedRevision` original sea antigua. Un replay no equivale a conflicto de revisión. La forma concreta de los DTO y errores es propuesta y no contrato final.

## Alternativas consideradas

DA-004 etiqueta una alternativa «C» sin especificar su descripción. Se contrastan como opciones generales: endpoints separados por cada acción, GraphQL y una API no versionada. No se afirma que fueran las alternativas originales ni que exista una especificación acordada.

## Justificación

REST ofrece una frontera clara para los recursos; el endpoint de comando representa explícitamente la transición de juego y evita tratar toda acción como edición arbitraria del estado.

## Consecuencias positivas

- Backend concentra validación, reglas y autorización.
- Las acciones pueden evolucionar como comandos tipados.
- Revisiones e idempotencia forman parte del contrato de mutación.
- Las respuestas pueden limitarse a proyecciones visibles.

## Consecuencias negativas

- Endpoint de comandos exige validación discriminada robusta.
- Catálogo de acciones y errores debe evolucionar con compatibilidad.
- Un único endpoint puede requerir buen modelado de tipos y documentación.

## Restricciones

- Autenticar y autorizar todas las operaciones privadas.
- Nunca aceptar tiradas, daño, progreso o resultados autoritativos del cliente.
- DTO de transporte no reutiliza documentos Mongo ni entidades de dominio.
- El servidor revalida la disponibilidad indicada por la UI.
- El frontend compara la revisión de cada respuesta con su revisión visible actual; no aplica resultados retrasados de una revisión inferior. Si recibe un replay antiguo, obtiene la última proyección visible mediante GET.
- Una respuesta de replay conserva la revisión del resultado original; no se presenta como snapshot actual de sesión.
- Errores no revelan detalles internos ni secretos.

## Riesgos

- Discriminadores no validados permiten acciones desconocidas.
- Reintento con nuevo `actionId` puede duplicar efectos; cliente debe reusar el ID.
- Respuestas idempotentes tardías pueden hacer retroceder la interfaz si el cliente no compara revisiones y no recupera el estado vigente.
- Respuestas extensas pueden filtrar contenido no visible.
- Evolución incompatible puede romper versiones de cliente.

Mitigación propuesta: esquema de runtime, contrato versionado, tests de seguridad y de replay, payloads limitados y respuestas creadas por proyección server-side.

## Decisiones de detalle pendientes

Rutas definitivas, catálogo de acciones, DTO (incluidos `revision` y posible `replayed`), formato de error, sincronización exacta del cliente, política 403/404, paginación, límites y esquema de compatibilidad. JSON ilustrativos de [api-design.md](../api-design.md) no son contratos aprobados.

## Trazabilidad

- **RF:** RF-USR-01, RF-USR-02, RF-SES-01 a RF-SES-04, RF-ADV-02 y RT-01, RT-02, RT-06.
- **DF:** DF-005, DF-010 y DF-011.
- **DA:** DA-004; complementa DA-002 y DA-003.
