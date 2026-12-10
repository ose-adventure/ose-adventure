# Modelo de dominio y persistencia

**Estado:** propuesta conceptual y de persistencia conforme a DA-003 y DA-006. No son esquemas MongoDB definitivos.

## Límites del modelo

El modelo diferencia identidad, personaje reutilizable, copia de personaje en partida, contenido inmutable y estado mutable. Una campaña persistente no forma parte del modelo operativo del MVP. La transferencia de progreso entre personaje y aventura no se resuelve en este documento.

## Entidades y objetos de valor

| Concepto | Responsabilidad |
|---|---|
| `User` | Identidad interna y propietario de recursos; el proveedor externo no es la identidad de dominio. |
| `ExternalIdentity` | Par de `issuer` y `subject` del Firebase ID token verificado, vinculado inequívocamente a un `User`; no se identifica por email. |
| `Character` | Personaje global reutilizable, si el usuario lo conserva en su colección. |
| `CharacterInstance` | Copia asociada a una partida; sus cambios quedan aislados del personaje global durante la sesión. |
| `GameSession` | Agregado raíz de una aventura individual, propietario, estado, referencias de versiones y revisión. |
| `GameState` | Localización/escena, reloj de juego, recursos, inventario de instancia, exploración y combate aplicable. |
| `Adventure` | Identidad y metadatos del catálogo. |
| `AdventureVersion` | Definición declarativa inmutable identificada por aventura, versión y schemaVersion. |
| `RulesProfileVersion` | Perfil declarativo con estrategias y versiones compatibles fijadas a una sesión. |
| `GameEvent` | Registro paginado de hechos aceptados para el diario; puede contener información interna y requiere proyección autorizada. |
| `ActionReceipt` | Resultado persistido de un `actionId`, necesario para idempotencia y recuperación de respuesta. La colección `action_receipts` está aprobada como refinamiento de DA-003; su forma física exacta se propone abajo. |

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

Las colecciones corresponden a DA-003 y DA-006. `action_receipts` es una colección aprobada como refinamiento de DA-003. La colección permite recuperar una acción aceptada sin depender de que el evento completo siga en una ventana limitada; su esquema, índice físico y política de retención son propuestas pendientes.

| Colección | Documento conceptual | Restricciones principales |
|---|---|---|
| `users` | Perfil interno, preferencias y referencias de identidades externas | Unicidad del identificador interno; clave externa única por `issuer` y `subject` verificados |
| `characters` | Personaje global | Propietario y revisión; no incluir estado autoritativo de cada sesión |
| `game_sessions` | Estado actual, instancia de personaje, referencias de contenido/reglas y revisión | Documento acotado; actualizar solo si propietario y revisión coinciden |
| `game_events` | Página/entrada de hechos de juego, vinculada a sesión y acción | Sin historial ilimitado embebido en sesión; ordenar por secuencia |
| `action_receipts` (colección aprobada) | Idempotencia y resultado recuperable de cada acción aceptada | Único por sesión y `actionId`; resultado confirmado en la misma transacción que sesión y eventos |
| `adventures` | Identidad y metadatos de catálogo | No contiene estado de sesión |
| `adventure_versions` | JSON publicado y referencias de versión | Inmutable después de publicar |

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

Cada comando lleva `actionId` único dentro de la sesión, `expectedRevision` y un payload tipado. El servidor calcula un fingerprint canónico del tipo y parámetros validados. El modelo conceptual propuesto para un recibo incluye `sessionId`, `actionId`, `requestFingerprint`, `originalExpectedRevision`, `resultingRevision`, referencias a eventos generados, resultado visible recuperable y `createdAt`. El resultado debe ser suficiente para recuperar la respuesta original sin incluir secretos ni estado interno. La forma exacta del esquema es una propuesta.

Flujo recomendado:

1. Autenticar al usuario y comprobar que la sesión le pertenece antes de leer o devolver un recibo.
2. Consultar `(sessionId, actionId)`. Si existe un resultado confirmado y su fingerprint coincide, devolver el resultado y `resultingRevision` originales sin evaluar de nuevo la acción. Esta comprobación precede a comparar la revisión esperada, por lo que el replay sigue siendo válido aunque la sesión ya avance. Si el fingerprint difiere, rechazar la reutilización del identificador.
3. Coordinar duplicados simultáneos antes de resolver reglas. Una reserva/claim único por `(sessionId, actionId)` que serialice la evaluación es una propuesta de implementación; los duplicados concurrentes deben esperar la resolución o recuperar el recibo confirmado, no iniciar nuevas tiradas. Una reserva en curso no equivale a una acción aceptada ni a un recibo exitoso.
4. Para una acción nueva, leer sesión y comparar `expectedRevision`. Una revisión obsoleta no muta estado.
5. Resolver la acción una sola vez; conservar el azar calculado durante los reintentos internos de la transacción.
6. En una única transacción MongoDB: aplicar actualización condicional de sesión (`revision == expectedRevision`), incrementar revisión, insertar todos los eventos y guardar/confirmar el resultado del recibo. Los tres efectos aceptados se hacen visibles juntos o ninguno.
7. Confirmar al cliente solo después del commit. Rechazar si el mismo `actionId` se presenta con otro fingerprint.
8. Ante respuesta perdida, el cliente reenvía el mismo `actionId` y payload. Tras autorizar, el servidor devuelve el resultado persistido, sin nueva tirada, recompensa, daño o transición.

El índice único propuesto es `(sessionId, actionId)`. Es la defensa final frente a ejecuciones simultáneas. Si una transacción pierde por clave duplicada/conflicto, el backend consulta el recibo ganador y, si el fingerprint coincide, devuelve el resultado confirmado. No debe convertir un resultado incierto en un éxito vacío.

Para un resultado de commit incierto, la propuesta es reintentar el commit según las directrices del driver y luego consultar el recibo en la fuente autoritativa. Si el commit se confirma, recuperar el recibo; si se confirma que se abortó, permitir reintentar con el mismo identificador; mientras el resultado siga incierto, devolver un error reintentable y no iniciar otra acción ni pedir un nuevo ID. La estrategia exacta de reserva, lease, retry y lectura queda pendiente de revisión.

No se aplicará expiración TTL automática durante el MVP. La política de retención sigue pendiente, debe cubrir reintentos posibles y no debe invalidar la recuperación de una acción aceptada. Los IDs no deben reutilizarse.

### Diagrama de transacción

```mermaid
sequenceDiagram
  participant C as Cliente
  participant A as API
  participant DB as MongoDB
  C->>A: comando + Firebase ID token
  A->>A: autenticar y autorizar sesión
  A->>A: actionId=A, expectedRevision=18
  A->>DB: buscar recibo (session, A)
  alt existe recibo confirmado con mismo fingerprint y usuario autorizado
    DB-->>A: resultado confirmado
    A-->>C: resultado y revisión originales
  else existe recibo con fingerprint diferente
    A-->>C: conflicto; no ejecutar
  else no existe
    A->>DB: coordinar claim único antes de resolver (propuesta)
    A->>A: validar y resolver una vez
    A->>DB: iniciar transacción
    A->>DB: CAS sesión revision=18 a 19
    A->>DB: insertar eventos y confirmar recibo
    A->>DB: commit
    DB-->>A: confirmación
    A-->>C: resultado y revision=19
  end
```

Si el CAS afecta cero documentos, no debe persistirse ningún evento ni resultado aceptado. El backend devuelve conflicto de revisión para la acción nueva. MongoDB y el driver deben operar en una topología que soporte transacciones; esto está aprobado como requisito por DA-003, pero despliegue y operación necesitan validación.

## Recuperación y conflictos

- Al reabrir, consultar la sesión propia y cargar su último snapshot confirmado junto con las versiones fijadas.
- Personajes y sesiones se ordenan por `createdAt` inmutable y `_id` como desempate único; no se usa `updatedAt` para paginación por cursor, porque su mutabilidad puede mover documentos entre páginas.
- Los eventos se consultan por `sequence` única dentro de la sesión, no como una lista ilimitada.
- Una acción concurrente con revisión antigua no sobrescribe la nueva; el cliente vuelve a consultar estado y opciones.
- Reintentos automáticos de transacción conservan el mismo resultado aleatorio de la invocación.
- Reintentos del cliente conservan `actionId`; nunca generar uno nuevo solo porque se perdió la respuesta.
- Errores permanentes (payload no válido, acción no disponible, falta de autorización) no crean recibos exitosos ni mutan sesión.
- No guardar secretos en diario visible; separar evento interno y su proyección autorizada si la forma de evento incluye secretos.

## Índices propuestos

Pendientes de confirmación con los esquemas y consultas reales:

- `users`: índice único de identidad externa `{ issuer: 1, subject: 1 }`; no asociar solo por correo.
- `characters`: `{ ownerId: 1, createdAt: -1, _id: -1 }` para listar la colección del usuario con cursor estable.
- `game_sessions`: `{ ownerId: 1, createdAt: -1, _id: -1 }` para listar sesiones propias; si el filtro `status` se usa para la consulta, `{ ownerId: 1, status: 1, createdAt: -1, _id: -1 }` es un índice adicional propuesto.
- `game_events`: `{ sessionId: 1, sequence: 1 }` único, para paginación estable.
- `action_receipts`: `{ sessionId: 1, actionId: 1 }` único. No aplicar TTL automático en el MVP.
- `adventures`: `{ status: 1, sortOrder: 1, _id: 1 }` para filtro de estado y orden estable de catálogo.
- `adventure_versions`: único `{ adventureId: 1, version: 1 }`.

Todos estos índices son propuestas, no configuración aprobada. Las consultas y cursores deben usar los mismos filtros y campos de orden indicados; el cursor opaco debe incluir los valores de orden y el tie-breaker (`_id` cuando corresponda). Las consultas sobre recursos del usuario incluyen condición de propietario o autorización equivalente en backend. `updatedAt` es mutable y puede provocar duplicados u omisiones entre páginas si se usa como cursor; reservarlo para vistas que acepten explícitamente esa inestabilidad o diseñar una estrategia de snapshot independiente.

## Límites de crecimiento

MongoDB impone un límite máximo de tamaño BSON por documento. El diseño mantiene sesiones compactas: no embeber diario, chat, logs o historial de todos los comandos; restringir parámetros y colecciones de estado a tamaños adecuados; paginar eventos; limitar tamaño del contenido importado y de narrativas. Los límites cuantitativos, política de archivo y medición de crecimiento están pendientes de aprobación operativa.

## Decisiones pendientes

No se fija esquema Mongoose, unidades de tiempo, catálogo de recursos, reglas de persistencia de personaje global, retención de eventos/recibos, límites cuantitativos, estrategia de backup o topología de despliegue. Cualquier decisión que afecte transferencia de progreso debe remitirse al Product Owner y respetar DF-004 y el MVP.

## Referencias

- Normativa: [architecture-decisions.md](architecture-decisions.md), DA-003, DA-004 y DA-006.
- Funcionalidad: [../product/functional-decisions.md](../product/functional-decisions.md), DF-003, DF-004, DF-010 y DF-011.
- Requisitos: RF-SES-01 a RF-SES-04, RF-CHR-01 a RF-CHR-04.
