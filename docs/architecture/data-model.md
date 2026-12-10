# Modelo de dominio y persistencia

**Estado:** propuesta conceptual y de persistencia conforme a DA-003 y DA-006. No son esquemas MongoDB definitivos.

## Límites del modelo

El modelo diferencia identidad, personaje reutilizable, copia de personaje en partida, contenido inmutable y estado mutable. Una campaña persistente no forma parte del modelo operativo del MVP. La transferencia de progreso entre personaje y aventura no se resuelve en este documento.

## Entidades y objetos de valor

| Concepto | Responsabilidad |
|---|---|
| `User` | Identidad interna y propietario de recursos; el proveedor externo no es la identidad de dominio. |
| `ExternalIdentity` | Par de proveedor e identificador externo verificado, vinculado inequívocamente a un `User`. |
| `Character` | Personaje global reutilizable, si el usuario lo conserva en su colección. |
| `CharacterInstance` | Copia asociada a una partida; sus cambios quedan aislados del personaje global durante la sesión. |
| `GameSession` | Agregado raíz de una aventura individual, propietario, estado, referencias de versiones y revisión. |
| `GameState` | Localización/escena, reloj de juego, recursos, inventario de instancia, exploración y combate aplicable. |
| `Adventure` | Identidad y metadatos del catálogo. |
| `AdventureVersion` | Definición declarativa inmutable identificada por aventura, versión y schemaVersion. |
| `RulesProfileVersion` | Perfil declarativo con estrategias y versiones compatibles fijadas a una sesión. |
| `GameEvent` | Registro paginado de hechos aceptados para el diario; puede contener información interna y requiere proyección autorizada. |
| `ActionReceipt` | Resultado persistido de un `actionId`, necesario para idempotencia y recuperación de respuesta. Su forma física exacta se propone abajo. |

Objetos de valor propuestos: `SessionId`, `UserId`, `CharacterId`, `Revision`, `ActionId`, `AdventureVersionRef`, `RulesProfileRef`, `GameClock` y `DiceResult`. Deben validarse en los bordes.

## Relaciones

```mermaid
erDiagram
  USER ||--o{ CHARACTER : owns
  USER ||--o{ GAME_SESSION : owns
  CHARACTER ||--o{ GAME_SESSION : source_for
  GAME_SESSION ||--|| CHARACTER_INSTANCE : contains
  ADVENTURE ||--|{ ADVENTURE_VERSION : publishes
  ADVENTURE_VERSION ||--o{ GAME_SESSION : pinned_by
  RULES_PROFILE_VERSION ||--o{ GAME_SESSION : pinned_by
  GAME_SESSION ||--o{ GAME_EVENT : records
  GAME_SESSION ||--o{ ACTION_RECEIPT : deduplicates
```

`Character` como fuente de una instancia es una relación de procedencia, no una promesa de sincronización. Una partida conserva su instancia aunque el personaje global cambie. Reglas de progresión global, transferencia de XP/objetos, muerte y sesiones simultáneas requieren decisión funcional adicional según DF-004.

## Persistencia propuesta

Las colecciones corresponden a DA-003 y DA-006. `action_receipts` se presenta como decisión de detalle recomendada porque hace verificable la idempotencia sin limitar la deduplicación a las últimas acciones; el documento DA no la fija expresamente, por lo que requiere aprobación junto con su retención.

| Colección | Documento conceptual | Restricciones principales |
|---|---|---|
| `users` | Perfil interno y referencias de identidades externas | Unicidad del identificador interno; clave externa única por proveedor |
| `characters` | Personaje global | Propietario y revisión; no incluir estado autoritativo de cada sesión |
| `game_sessions` | Estado actual, instancia de personaje, referencias de contenido/reglas y revisión | Documento acotado; actualizar solo si propietario y revisión coinciden |
| `game_events` | Página/entrada de hechos de juego, vinculada a sesión y acción | Sin historial ilimitado embebido en sesión; ordenar por secuencia |
| `action_receipts` (propuesta) | Clave de acción, fingerprint, estado confirmado y respuesta reproducible | Único por sesión y `actionId`; insertar en la transacción |
| `adventures` | Identidad y metadatos de catálogo | No contiene estado de sesión |
| `adventure_versions` | JSON publicado y referencias de versión | Inmutable después de publicar |

Una alternativa pendiente es hacer que una entrada de `game_events` sea el recibo único de cada comando aceptado, incluyendo eventos emitidos y respuesta reproducible. Solo debe elegirse una forma física; no duplicar sin necesidad el mismo registro en dos colecciones.

## Estado embebido de sesión

`game_sessions` contiene un snapshot suficiente para reanudar sin replay:

```json
{
  "_id": "session-id",
  "ownerId": "internal-user-id",
  "characterSourceId": "character-id",
  "adventure": { "id": "demo-adventure", "version": "1.0.0" },
  "rulesProfile": { "id": "ose-classic", "version": "1.0.0" },
  "revision": 18,
  "status": "active",
  "state": {
    "sceneId": "crossroads",
    "locationId": "north-road",
    "gameClock": { "units": 12, "scale": "UNRESOLVED" },
    "characterInstance": {},
    "resources": {}
  }
}
```

Es un ejemplo estructural, no un contrato aprobado ni una selección de escala de tiempo o reglas. No se persiste un catálogo ilimitado de acontecimientos dentro de `state`.

## Historial, revisión e idempotencia

Cada comando lleva `actionId` único generado por el cliente, `expectedRevision` y un payload tipado. El servidor calcula un fingerprint canónico del tipo y parámetros validados.

Flujo recomendado:

1. Autenticar usuario y comprobar que la sesión le pertenece.
2. Consultar recibo por `(sessionId, actionId)` antes de resolver dados o efectos.
3. Si existe y el fingerprint coincide, devolver el resultado ya confirmado. Si difiere, responder conflicto y no ejecutar.
4. Leer sesión y comparar `expectedRevision`. Una revisión obsoleta no muta estado.
5. Resolver la acción; el resultado de azar usado se conserva en el contexto de la misma invocación para que un reintento interno de transacción no vuelva a tirar.
6. En una única transacción MongoDB: aplicar actualización condicional de sesión (`revision == expectedRevision`), incrementar revisión, insertar eventos y guardar recibo/resultado.
7. Confirmar al cliente solo después del commit.
8. Ante respuesta perdida, el cliente reenvía el mismo `actionId` y payload. El servidor devuelve el resultado persistido, sin nueva tirada, recompensa o transición.

La unicidad en base de datos es la última defensa ante dos peticiones concurrentes con el mismo `actionId`. Si una transacción pierde por clave duplicada/conflicto, el backend lee el recibo ganador y devuelve ese resultado. Si no hay recibo confirmado, comunica conflicto o error y permite reintento con el mismo identificador según la política aprobada. No debe transformar errores en respuestas de éxito vacías.

Los recibos necesitan un periodo de retención que cubra reintentos posibles. Expirar recibos demasiado pronto puede permitir que un cliente antiguo repita efectos; la retención queda pendiente. Los IDs no deben reutilizarse.

### Diagrama de transacción

```mermaid
sequenceDiagram
  participant C as Cliente
  participant A as API
  participant DB as MongoDB
  C->>A: comando actionId=A, expectedRevision=18
  A->>DB: buscar recibo (session, A)
  alt existe recibo con mismo fingerprint
    DB-->>A: resultado confirmado
    A-->>C: devolver resultado previo
  else no existe
    A->>A: validar y resolver una vez
    A->>DB: iniciar transacción
    A->>DB: CAS sesión revision=18 a 19
    A->>DB: insertar eventos y recibo único
    A->>DB: commit
    DB-->>A: confirmación
    A-->>C: resultado y revision=19
  end
```

Si el CAS afecta cero documentos, no debe persistirse ningún evento. El backend devuelve conflicto de revisión. MongoDB y el driver deben operar en una topología que soporte transacciones; esto está aprobado como requisito por DA-003, pero despliegue y operación necesitan validación.

## Recuperación y conflictos

- Al reabrir, consultar la sesión propia y cargar su último snapshot confirmado junto con las versiones fijadas.
- Los eventos se consultan por cursor/orden, no como una lista ilimitada.
- Una acción concurrente con revisión antigua no sobrescribe la nueva; el cliente vuelve a consultar estado y opciones.
- Reintentos automáticos de transacción conservan el mismo resultado aleatorio de la invocación.
- Reintentos del cliente conservan `actionId`; nunca generar uno nuevo solo porque se perdió la respuesta.
- Errores permanentes (payload no válido, acción no disponible, falta de autorización) no crean recibos exitosos ni mutan sesión.
- No guardar secretos en diario visible; separar evento interno y su proyección autorizada si la forma de evento incluye secretos.

## Índices propuestos

Pendientes de confirmación con los esquemas y consultas reales:

- `users`: índice único de identidad externa `(provider, subject)`; no asociar solo por correo.
- `characters`: `{ ownerId: 1, updatedAt: -1 }` para listar colección del usuario.
- `game_sessions`: `{ ownerId: 1, status: 1, updatedAt: -1 }` para recuperar/listar sesiones propias.
- `game_events`: `{ sessionId: 1, sequence: 1 }` único, para paginación estable.
- `action_receipts`: `{ sessionId: 1, actionId: 1 }` único; posible TTL solo después de aprobar retención y garantías de replay.
- `adventures`: `{ status: 1, sortOrder: 1 }` o índice acorde a catálogo.
- `adventure_versions`: único `{ adventureId: 1, version: 1 }`.

Todas las consultas sobre recursos del usuario deben incluir condición de propietario o realizar autorización equivalente en el backend.

## Límites de crecimiento

MongoDB impone un límite máximo de tamaño BSON por documento. El diseño mantiene sesiones compactas: no embeber diario, chat, logs o historial de todos los comandos; restringir parámetros y colecciones de estado a tamaños adecuados; paginar eventos; limitar tamaño del contenido importado y de narrativas. Los límites cuantitativos, política de archivo y medición de crecimiento están pendientes de aprobación operativa.

## Decisiones pendientes

No se fija esquema Mongoose, unidades de tiempo, catálogo de recursos, reglas de persistencia de personaje global, retención de eventos/recibos, límites cuantitativos, estrategia de backup o topología de despliegue. Cualquier decisión que afecte transferencia de progreso debe remitirse al Product Owner y respetar DF-004 y el MVP.

## Referencias

- Normativa: [architecture-decisions.md](architecture-decisions.md), DA-003, DA-004 y DA-006.
- Funcionalidad: [../product/functional-decisions.md](../product/functional-decisions.md), DF-003, DF-004, DF-010 y DF-011.
- Requisitos: RF-SES-01 a RF-SES-04, RF-CHR-01 a RF-CHR-04.
