# Diseño de API

**Estado:** propuesta de contratos y convenciones bajo DA-004. Los ejemplos no son contratos aprobados.

## Principios

- REST versionado con prefijo `/api/v1`.
- Recursos se consultan/modifican mediante endpoints REST; acciones de juego se envían como comandos a la sesión.
- NestJS autentica, autoriza, valida entradas en ejecución y calcula todo resultado autoritativo.
- DTO públicos, entidades de dominio y documentos MongoDB son modelos separados.
- Respuestas limitadas a estado visible, opciones habilitadas y acontecimientos autorizados.
- Cada recurso de usuario se consulta con identidad interna obtenida del token verificado.

## Recursos propuestos

```text
GET    /api/v1/characters
POST   /api/v1/characters
GET    /api/v1/characters/{characterId}
GET    /api/v1/adventures
GET    /api/v1/adventures/{adventureId}
POST   /api/v1/sessions
GET    /api/v1/sessions
GET    /api/v1/sessions/{sessionId}
GET    /api/v1/sessions/{sessionId}/events
POST   /api/v1/sessions/{sessionId}/actions
```

Los métodos de actualización de personaje, catálogo exacto de acciones y selección del usuario para iniciar sesión deben derivarse de los RF y especificarse en tareas posteriores. La lista anterior es propuesta.

## Autenticación y autorización

Las rutas de recursos privados requieren `Authorization: Bearer <Firebase ID token>`. Un guard NestJS valida el token mediante el adaptador de Firebase Admin y resuelve `UserId` interno. El cliente no aporta autoridad mediante `ownerId`; IDs de recursos son selectores, no prueba de acceso.

El backend debe autenticar y verificar propiedad para cada GET, comando y página de eventos. Un recurso inexistente o ajeno puede recibir una respuesta uniforme según política para reducir enumeración; la política exacta requiere aprobación. No incluir contenido secreto en errores.

## Iniciar una sesión

Propuesta ilustrativa:

```http
POST /api/v1/sessions
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "adventureId": "demo-adventure",
  "characterId": "character-123"
}
```

El servidor resuelve versión de aventura y perfil de reglas disponibles, crea una `CharacterInstance` aislada, aplica validaciones y devuelve la sesión visible. El cliente no elige una versión no publicada ni altera el estado inicial. Las reglas de personaje simultáneamente activo y transferencia siguen pendientes.

## Comando de acción

El endpoint único de comandos acepta un tipo discriminado. Ejemplo:

```http
POST /api/v1/sessions/session-123/actions
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "actionId": "01JEXAMPLEUNIQUEACTION",
  "expectedRevision": 18,
  "actionType": "CHOOSE",
  "parameters": {
    "choiceId": "take-north-road"
  }
}
```

`actionType` y su esquema de `parameters` se validan en tiempo de ejecución contra una unión discriminada permitida. `actionId` debe mantenerse idéntico en el reintento de la misma intención. Reutilizar el ID con otro fingerprint produce conflicto. `expectedRevision` impide sobrescribir estado concurrente.

Ejemplo orientativo de respuesta:

```json
{
  "sessionId": "session-123",
  "revision": 19,
  "status": "active",
  "visibleState": {
    "sceneId": "north-road",
    "locationId": "north-road"
  },
  "availableActions": [
    { "actionType": "MOVE", "label": "Continue" }
  ],
  "events": [
    { "eventId": "event-987", "kind": "LOCATION_CHANGED", "text": "..." }
  ],
  "replayed": false
}
```

Este JSON no fija nombres definitivos. `replayed` es una opción de contrato para indicar que se devuelve un resultado confirmado anteriormente. Ni eventos ni acciones visibles deben incluir secretos, reglas internas o identificadores no autorizados.

## Control de concurrencia e idempotencia

- Respuesta exitosa se produce después de la transacción que confirma estado y evento/recibo.
- Un `actionId` previamente confirmado con el mismo payload devuelve el resultado original y no vuelve a resolver dados, efectos ni recompensas.
- Si el mismo ID llega con contenido distinto, se rechaza como conflicto.
- Revisión obsoleta se rechaza sin mutación; cliente vuelve a consultar la sesión.
- Un timeout/caída después de commit no permite deducir que la acción falló. El cliente debe repetir mismo ID.
- La respuesta idempotente debe conservar suficiente resultado visible para repetirlo o reconstruirlo sin recalcular el juego.

La ubicación y retención del recibo son detalles pendientes, documentados como propuesta en [data-model.md](data-model.md).

## Estado visible y acciones disponibles

La API devuelve una proyección del estado calculada en servidor. Las acciones disponibles son una ayuda de interfaz, no autorización definitiva: cada comando se valida de nuevo con estado vigente. Las condiciones secretas y escenas no reveladas no se envían en colecciones ocultas o campos marcados como invisibles.

## Validación de parámetros

Cada `actionType` tiene DTO/tipo de entrada estrecho con límites de longitud, conteo y formato. Validación estática TypeScript no valida JSON HTTP en runtime. Rechazar tipos desconocidos, campos no permitidos según la política del DTO y referencias inexistentes. Validar de nuevo reglas de dominio y pertenencia; no aceptar totales, daños, tiradas o efectos calculados por el cliente.

La elección concreta entre la estrategia de validación ya configurada para NestJS, un esquema compartido o biblioteca especializada queda pendiente de comprobar al inicializar el proyecto.

## Errores HTTP propuestos

Usar códigos estables y un cuerpo estructurado sin stack traces. Como propuesta:

| HTTP | Uso |
|---|---|
| 400 | DTO malformado o parámetros inválidos |
| 401 | Token ausente, inválido o expirado |
| 403 | Acción no permitida según política de autorización |
| 404 | Recurso no encontrado o no visible |
| 409 | Revisión obsoleta, `actionId` reutilizado con payload distinto o conflicto de estado |
| 422 | Comando estructuralmente válido pero no aplicable al estado/reglas actuales |
| 429 | Límite de frecuencia excedido, si se configura |
| 500 | Error inesperado genérico, sin detalles internos |
| 503 | Dependencia temporalmente no disponible cuando corresponda |

Ejemplo de error propuesto:

```json
{
  "type": "https://example.invalid/problems/session-revision-conflict",
  "title": "Session revision conflict",
  "status": 409,
  "code": "SESSION_REVISION_CONFLICT",
  "requestId": "request-456"
}
```

`example.invalid` es marcador, no dominio del proyecto. Contrato definitivo de error y decisiones 403/404 requieren revisión.

## Paginación

Personajes, sesiones y eventos deben paginarse cuando el conjunto crezca. Propuesta: cursor opaco y orden estable `(createdAt, _id)` para listas, `(sequence)` para diario; no confiar en un `limit` ilimitado del cliente. El tamaño máximo, formato del cursor y orden final quedan pendientes. Respuestas de eventos filtran por autorización y visibilidad.

## Evolución y compatibilidad

Cambios incompatibles de API requieren nueva versión mayor bajo prefijo de ruta. Cambios aditivos deben considerar clientes existentes y DTOs estrictos. No exponer tipos internos como contrato. En despliegues, mantener compatibilidad de esquema de persistencia durante migraciones cuando sesiones vigentes dependan de versiones anteriores.

## Referencias

- Normativa: [architecture-decisions.md](architecture-decisions.md), DA-002, DA-003 y DA-004.
- Seguridad: [security.md](security.md).
- Modelo de acción: [data-model.md](data-model.md).
- RF: RF-USR-01, RF-SES-01 a RF-SES-04, RF-ADV-02 y RT-01, RT-02, RT-06.
