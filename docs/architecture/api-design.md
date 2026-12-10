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

Las rutas de recursos privados requieren `Authorization: Bearer <Firebase ID token>`. Angular obtiene el token con Firebase Client SDK; un guard NestJS valida ese Firebase ID token mediante Firebase Admin SDK a través de un adaptador de infraestructura y resuelve el `UserId` interno. Google es un proveedor de Firebase Authentication, no el emisor del token que consume la API. El cliente no aporta autoridad mediante `ownerId`; IDs de recursos son selectores, no prueba de acceso.

El backend valida firma, issuer, audience y expiración. Identifica la identidad externa mediante el par verificado `issuer` y `subject`, nunca por email. No enlaza automáticamente cuentas por coincidencia de email; el `UserId` interno es independiente de Firebase y Google, el alta de usuario es idempotente y los roles/permisos de aplicación son controlados por backend.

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

`actionType` y su esquema de `parameters` se validan en tiempo de ejecución contra una unión discriminada permitida. `actionId` es único dentro de la sesión y debe mantenerse idéntico en el reintento de la misma intención. Reutilizar el ID con otro fingerprint produce conflicto. `expectedRevision` impide sobrescribir estado concurrente para acciones nuevas.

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

Este JSON no fija nombres definitivos. `revision` representa la revisión resultante asociada a esta acción, no necesariamente la revisión actual de la sesión. En un replay es la revisión original en que se confirmó la acción. `replayed` es una opción de contrato para indicar que se devuelve un resultado confirmado anteriormente. Esta representación es una propuesta técnica, no un contrato aprobado. Ni eventos ni acciones visibles deben incluir secretos, reglas internas o identificadores no autorizados.

## Control de concurrencia e idempotencia

- Respuesta exitosa se produce después de la transacción que confirma atómicamente estado, eventos y recibo en `action_receipts`. La colección es un refinamiento aprobado de DA-003.
- Primero se autentica al usuario y se comprueba la propiedad de la sesión; solo entonces se consulta el recibo.
- Un `actionId` previamente confirmado con el mismo fingerprint devuelve el resultado original y su revisión resultante sin volver a resolver, tirar dados, aplicar daño ni otorgar recompensas. El replay válido se busca antes de rechazar `expectedRevision` por obsoleta; por eso un resultado confirmado continúa recuperable aunque la sesión ya esté en una revisión posterior.
- Si el mismo ID llega con contenido distinto, se rechaza como conflicto.
- Una acción nueva con revisión obsoleta se rechaza sin mutación; cliente vuelve a consultar la sesión. Esto es distinto del replay de una acción previamente aceptada.
- Un timeout/caída después de commit no permite deducir que la acción falló. El cliente debe repetir mismo ID.
- La respuesta idempotente conserva suficiente resultado visible original para recuperarlo sin recalcular el juego y sin exponer información interna o secreta.
- Duplicados concurrentes deben coordinarse para que una sola ejecución resuelva la acción. El índice único propuesto `{ sessionId, actionId }` sirve como última defensa; reservar una clave antes de resolver es una posible implementación y sigue pendiente de revisión.

### Respuestas retrasadas y recuperación del estado vigente

El resultado de replay describe el estado visible de la revisión original de la acción; no sustituye al estado más nuevo de la sesión. El frontend debe mantener la revisión visible más alta y:

1. comparar cada respuesta de acción con la revisión visible actual;
2. descartar cualquier respuesta de menor revisión para actualizar el estado visible o añadir eventos al diario, aunque se procese como confirmación de la acción original;
3. cuando la respuesta recuperada sea antigua, o llegue fuera de orden después de otra respuesta más nueva, consultar `GET /api/v1/sessions/{sessionId}` y aplicar únicamente una proyección cuya revisión no sea menor que la ya visible;
4. ante conflicto de revisión de una acción nueva, obtener el estado autoritativo y actualizar opciones antes de pedir una nueva acción.

La comparación de revisiones monotónicas y el GET de recuperación son requisitos de comportamiento. La inclusión de `replayed`, la forma del resultado y el protocolo exacto de sincronización son propuestas técnicas aún no aprobadas. El cliente no genera un nuevo `actionId` para intentar recuperar un resultado perdido. El esquema y retención de recibos se detallan en [data-model.md](data-model.md); no se propone TTL automático durante el MVP.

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

Personajes, sesiones y eventos deben paginarse cuando el conjunto crezca. Propuesta: cursores opacos; personajes y sesiones ordenados por `(createdAt DESC, _id DESC)` y diario por `sequence ASC`, único dentro de una sesión. `createdAt` es preferible a `updatedAt`, porque el campo mutable puede mover documentos entre páginas y causar omisiones o duplicados. Si la lista de sesiones filtra por `status`, ese filtro debe formar parte de la consulta e índice correspondiente. El catálogo puede ordenar por `(sortOrder ASC, _id ASC)` después de filtrar por estado. Los índices propuestos correspondientes se detallan en [data-model.md](data-model.md). El cursor codifica los valores de orden y el tie-breaker (`_id` cuando corresponda); formatos exactos, tamaños máximos e índices finales siguen siendo propuestas. Las respuestas de eventos filtran por autorización y visibilidad.

## Evolución y compatibilidad

Cambios incompatibles de API requieren nueva versión mayor bajo prefijo de ruta. Cambios aditivos deben considerar clientes existentes y DTOs estrictos. No exponer tipos internos como contrato. En despliegues, mantener compatibilidad de esquema de persistencia durante migraciones cuando sesiones vigentes dependan de versiones anteriores.

## Referencias

- Normativa: [architecture-decisions.md](architecture-decisions.md), DA-002, DA-003 y DA-004.
- Seguridad: [security.md](security.md).
- Modelo de acción: [data-model.md](data-model.md).
- RF: RF-USR-01, RF-SES-01 a RF-SES-04, RF-ADV-02 y RT-01, RT-02, RT-06.
