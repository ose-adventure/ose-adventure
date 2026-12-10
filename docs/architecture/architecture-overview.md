# Arquitectura general

**Estado:** propuesta técnica derivada de las decisiones arquitectónicas aprobadas DA-001 a DA-007. No certifica una implementación existente.

## Alcance y fuentes

Esta arquitectura orienta el MVP descrito en [../product/mvp-scope.md](../product/mvp-scope.md). Las decisiones DA de [architecture-decisions.md](architecture-decisions.md) son normativas. Los contratos, nombres de componentes y detalles no fijados allí se identifican como propuestas y requieren revisión antes de implementarse.

## Estado actual y arquitectura objetivo

El repositorio contiene documentación de producto y decisiones, pero no se ha encontrado un workspace Nx, aplicaciones, bibliotecas, manifiestos de paquetes ni configuración de CI. Existe un ADR aceptado de NestJS en `.github/docs/decisions/ADR-001-use-nestjs.md`; se conserva sin cambios. La estructura y componentes descritos aquí son el objetivo propuesto.

## Estilo arquitectónico

Se adopta un monolito modular NestJS para la aplicación de servidor y una aplicación Angular. Ambas se comunican mediante REST. Las reglas y la navegación de aventuras se ejecutan en bibliotecas TypeScript puras, coordinadas por casos de uso del servidor. MongoDB almacena perfiles, personajes, sesiones, acontecimientos y el catálogo publicado.

No se proponen microservicios, un editor de aventuras ni plugins cargados dinámicamente para el MVP.

## Componentes y responsabilidades

| Componente | Responsabilidad |
|---|---|
| Angular (`apps/web`) | Presentación, entrada de acciones, estado visible y manejo de estados de carga y error. No calcula resultados autoritativos ni recibe secretos. |
| API NestJS (`apps/api`) | Validación de transporte, verificación de identidad, autorización, casos de uso, orquestación, mapeo de DTO y persistencia. |
| Dominio de juego (`libs/game-domain`) | Tipos, invariantes y transiciones del estado de personajes y partidas, sin framework ni persistencia. |
| Motor de reglas (`libs/game-engine`) | Estrategias OSE versionadas, perfil declarativo y resolución determinista con aleatoriedad inyectada. |
| Motor de aventuras (`libs/adventure-engine`) | Validación y evaluación declarativa de escenas, condiciones, acciones, efectos y disparadores. |
| Contenido (`libs/game-content`) | Fuentes versionadas de aventuras oficiales y originales mantenidas en Git. |
| Contratos API (`libs/contracts/api`) | Tipos públicos de petición y respuesta independientes de entidades y documentos MongoDB. |
| Adaptadores MongoDB | Repositorios, esquemas e índices bajo la infraestructura de `apps/api`; nunca dentro de los motores. |
| Firebase Authentication | Identidad externa. NestJS verifica los ID tokens; MongoDB conserva el perfil interno y los recursos. |

La coordinación de los motores se realiza desde la capa de aplicación. `GameSessionService` es un nombre de referencia propuesto, no un contrato obligatorio.

## Vista de componentes

```mermaid
flowchart LR
  Player[Jugador] --> Web[Angular: apps/web]
  Web -->|REST /api/v1 + ID token| API[NestJS: apps/api]
  Web -->|Inicio de sesión Google| Firebase[Firebase Authentication]
  Firebase -->|ID token| Web
  API -->|verifica ID token| Firebase
  API --> App[Casos de uso / aplicación]
  App --> Domain[game-domain]
  App --> Rules[game-engine]
  App --> Adventure[adventure-engine]
  App --> Content[game-content / importador]
  App --> Repos[Adaptadores MongoDB]
  Repos --> Mongo[(MongoDB)]
  Git[Git: contenido oficial] -->|validar e importar| Import[Proceso de publicación]
  Import --> Mongo
```

La flecha Firebase → Web representa la emisión del token por el proveedor, no una llamada del backend a Google. La verificación del token ocurre en NestJS.

## Flujo de autenticación

1. El usuario inicia la autenticación con Google a través de Firebase Authentication desde Angular.
2. Firebase devuelve un ID token al cliente.
3. Angular lo envía en la cabecera de autorización de una petición REST.
4. NestJS verifica firma, emisor, audiencia y vigencia usando Firebase Admin SDK y configuración segura del servidor.
5. El backend resuelve la identidad externa a un `User` interno. El alta del perfil en el primer acceso debe ser idempotente.
6. El caso de uso autoriza cada recurso con el `userId` derivado del token; no confía en un propietario enviado por el cliente.

Google es el proveedor principal aprobado por DA-002. Que sea el único proveedor, el plan comercial de Firebase y las políticas de cuenta siguen pendientes.

## Ejecución de acción de juego

1. Angular presenta únicamente las acciones visibles y envía `actionType`, parámetros validados en servidor, `actionId` e `expectedRevision`.
2. NestJS autentica, identifica la sesión y comprueba su propiedad.
3. La aplicación busca primero un recibo de `actionId`. Si ya se confirmó la misma acción, devuelve su resultado confirmado sin volver a tirar dados ni aplicar efectos.
4. Comprueba revisión y precondiciones; valida el comando discriminado por tipo.
5. Orquesta el motor de aventuras y el perfil versionado del motor de reglas. El contenido no puede seleccionar extensiones que no estén registradas y disponibles.
6. El dominio produce el estado candidato y los acontecimientos. Se construye una proyección visible que excluye secretos.
7. En una transacción, actualiza la sesión con control de revisión y persiste el recibo/evento. Solo se responde como éxito después del commit.
8. Angular recibe el estado visible, acciones disponibles y nueva revisión.

```mermaid
sequenceDiagram
  actor P as Jugador
  participant W as Angular
  participant A as API NestJS
  participant U as Caso de uso
  participant E as Motores
  participant M as MongoDB
  P->>W: Selecciona una acción
  W->>A: POST /sessions/{id}/actions + token
  A->>A: Verificar identidad y autorización
  A->>U: Comando validado
  U->>M: Buscar recibo actionId
  alt Acción confirmada previamente
    M-->>U: Recibo y resultado confirmado
    U-->>W: Resultado previo, sin volver a resolver
  else Acción nueva
    U->>M: Leer sesión y revisión
    U->>E: Evaluar acción con versiones fijadas
    E-->>U: Estado candidato y acontecimientos
    U->>M: Transacción: CAS + evento/recibo
    M-->>U: Commit
    U-->>W: Proyección visible y nueva revisión
  end
  W-->>P: Mostrar estado visible
```

## Persistencia y recuperación

La sesión contiene el estado actual acotado y una revisión monotónica. Los acontecimientos se guardan en `game_events`, fuera del documento de sesión. Cada acción aceptada actualiza la sesión y registra el historial/recibo dentro de una transacción MongoDB. La estrategia de idempotencia debe asegurar un registro único por sesión y `actionId`; el índice y forma exacta del recibo son propuestas detalladas en [data-model.md](data-model.md).

La consulta de recuperación carga el último estado confirmado y la versión exacta de aventura y reglas que referencia la sesión. No reconstruye la partida reproduciendo todo el historial. Recuperación significa reanudar el último autoguardado, no deshacer acciones ni restaurar checkpoints.

## Publicación de aventuras

El contenido oficial se edita y revisa en Git. El proceso de publicación valida formato, esquema, referencias, transiciones y extensiones antes de importar una nueva versión en MongoDB. La versión ya publicada es inmutable; cada sesión fija una versión. El MVP utiliza un importador sencillo, no un editor o portal comunitario.

```mermaid
sequenceDiagram
  participant Git as Repositorio Git
  participant V as Validador
  participant I as Importador
  participant M as MongoDB
  participant S as Sesión de juego
  Git->>V: Aventura JSON versionada
  V->>V: Esquema, referencias y extensiones
  alt Contenido válido
    V->>I: Definición validada
    I->>M: Insertar nueva versión inmutable
    M-->>I: Versión publicada
  else Contenido inválido
    V-->>Git: Error de validación explícito
  end
  S->>M: Cargar versión fijada al iniciar
```

El mecanismo de despliegue/importación, las credenciales y la identidad del publicador quedan pendientes de diseño operativo.

## Estado interno y estado visible

El backend mantiene secretos, condiciones no reveladas, encuentros no descubiertos, resultados internos y estado completo de la partida. Una proyección de lectura construye la respuesta de jugador y el diario. Debe excluir datos secretos en respuestas normales y de error; ocultarlos solo en Angular no es una medida de seguridad. Las proyecciones y consultas se autorizan según la sesión y su propietario.

## Trazabilidad funcional

| Requisitos MVP | Componentes principales | Decisiones |
|---|---|---|
| RF-USR-01, RF-USR-02 | `web`, autenticación, API, `users`, `characters` | DA-002, DA-003, DA-004 |
| RF-CHR-01 a RF-CHR-04 | API, `game-domain`, `game-engine`, `characters`, instancia de sesión | DA-003, DA-005 |
| RF-RUL-01 a RF-RUL-06 | `game-engine`, perfiles versionados | DA-005 |
| RF-ADV-01 a RF-ADV-05 | `adventure-engine`, registro de extensiones, `game-content` | DA-005, DA-006, DA-007 |
| RF-EXP-01 a RF-EXP-04 | `adventure-engine`, `game-domain`, `game-engine` según regla aprobada | DA-005, DA-007 |
| RF-SES-01 a RF-SES-04 | API, `game-domain`, `game_sessions`, `game_events` | DA-003, DA-004 |
| RF-CNT-01, RF-CNT-02 | Git, importador, `adventures`, `adventure_versions` | DA-006 |

No se detecta un RF del MVP sin componente arquitectónico candidato. La cobertura no resuelve los detalles de reglas, criterios de aceptación ni licencias pendientes.

## Decisiones de detalle pendientes

Contratos definitivos, versiones de dependencias, esquema JSON, estrategias OSE verificadas, proveedor adicional de identidad, plan de Firebase, configuración de despliegue MongoDB, índices y política de retención requieren aprobación o especificación. Véase [architecture-decisions.md](architecture-decisions.md).
