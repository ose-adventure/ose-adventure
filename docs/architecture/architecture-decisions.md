# OSE Adventure — Decisiones arquitectónicas

**Estado:** decisiones generales aprobadas por el responsable del producto.  
**Fecha:** 2026-12-10  
**Versión del documento:** 1.1  
**Ubicación prevista:** `docs/architecture/architecture-decisions.md`

## 1. Propósito y alcance

Este documento consolida las siete decisiones arquitectónicas (DA) aprobadas para OSE Adventure. Es una entrada normativa para el agente Architect y para los agentes de implementación. No sustituye los requisitos funcionales, las decisiones funcionales DF-001 a DF-012 ni los ADR individuales disponibles en docs/architecture/adr/. La aprobación de una arquitectura no implica que esté implementada ni que se hayan aprobado todos sus detalles técnicos.

El MVP es una aplicación web de aventuras individuales para un jugador que controla un personaje, basada en OSE Classic. Se priorizan la simplicidad operativa, la extensibilidad controlada, la seguridad, la recuperación de partidas y la separación entre reglas, narrativa e infraestructura. Las campañas persistentes, el editor comunitario y las variantes avanzadas quedan fuera del MVP.

## 2. Registro de decisiones

| ID | Decisión aprobada | Alternativa |
|---|---|---|
| DA-001 | Monorepo Nx modular por responsabilidades | B |
| DA-002 | Firebase Authentication con Google como proveedor principal | B |
| DA-003 | Persistencia híbrida MongoDB | C |
| DA-004 | REST para recursos y comandos para acciones de juego | C |
| DA-005 | Motor modular de reglas con perfiles declarativos | C |
| DA-006 | Git como origen oficial y MongoDB como catálogo de aventuras | C |
| DA-007 | Registro modular de extensiones TypeScript | C |

## 3. DA-001 — Monorepo Nx y organización del código

**Estado:** aprobada.

### Contexto y decisión

Se adopta un monorepo Nx con Angular, NestJS y bibliotecas TypeScript separadas por responsabilidad. El backend será un monolito modular, no un conjunto de microservicios. Se evita tanto una biblioteca compartida indiscriminada como la creación prematura de un proyecto Nx por cada funcionalidad.

### Estructura de referencia

```text
ose-adventure/
├── apps/
│   ├── web/
│   ├── api/
│   └── web-e2e/
├── libs/
│   ├── game-domain/
│   ├── game-engine/
│   ├── adventure-engine/
│   ├── game-content/
│   └── contracts/
│       └── api/
├── docs/
│   ├── product/
│   ├── architecture/
│   │   └── adr/
│   ├── rules/
│   └── agents/
└── .github/
```

| Proyecto | Responsabilidad | Dependencias internas de referencia |
|---|---|---|
| web | Interfaz Angular y experiencia del jugador | contracts/api |
| api | Orquestación NestJS, autenticación, persistencia y transporte | dominio, motores, contratos y contenido |
| game-domain | Entidades, tipos e invariantes | Ninguna |
| game-engine | Mecánicas y reglas OSE | game-domain |
| adventure-engine | Narrativa, exploración y extensiones | game-domain |
| game-content | Definiciones de contenido oficial | game-domain, si es necesario |
| contracts/api | Contratos públicos de transporte | Ninguna |
| web-e2e | Pruebas de extremo a extremo | Según configuración de pruebas |

### Restricciones y consecuencias

- Los motores y el dominio no dependen de Angular, NestJS, MongoDB ni Firebase.
- El frontend no importa motores, modelos internos ni contenido secreto.
- No se permiten dependencias circulares; Nx y ESLint verificarán los límites.
- La coordinación de motores corresponde a la capa de aplicación; `GameSessionService` es el nombre de referencia propuesto.
- Las funcionalidades pueden comenzar como directorios internos y extraerse cuando exista una necesidad justificada.
- Se favorecen pruebas independientes y ámbitos claros de trabajo para los agentes.

**Pendiente:** etiquetas Nx, reglas ESLint exactas, configuración de proyectos, versiones de herramientas y ubicación definitiva de adaptadores.

## 4. DA-002 — Autenticación y gestión de identidad

**Estado:** aprobada para Firebase Authentication y Google como proveedor principal.

### Contexto y decisión

Se delega la autenticación en Firebase Authentication para evitar implementar y mantener un sistema propio de contraseñas. Angular utiliza el SDK cliente y NestJS verifica los ID tokens mediante Firebase Admin SDK. MongoDB conserva el perfil interno y los datos de juego; NestJS controla la autorización.

### Restricciones

- Identificador interno de usuario independiente del proveedor externo.
- Asociación inequívoca de la identidad externa al usuario interno; no vincular cuentas únicamente por coincidencia de correo electrónico.
- Creación del perfil interno en el primer acceso autenticado, de forma idempotente.
- Verificación de tokens en el servidor y comprobación de propiedad y permisos sobre cada recurso protegido.
- No almacenar contraseñas de Google ni confiar en roles enviados por el cliente.
- Firebase se utiliza para identidad, no como sustituto de MongoDB o NestJS. Firestore queda fuera del diseño inicial.
- Las credenciales administrativas permanecen exclusivamente en el servidor.

### Justificación y consecuencias

Reduce el esfuerzo de seguridad y facilita el acceso con Google, a cambio de dependencia de un proveedor externo y de sus cuotas y condiciones. La separación de identidad y perfil interno facilita una futura evolución del proveedor.

**Pendiente:** confirmar Google como único método del MVP y el plan Spark; ambos son propuestas, no decisiones cerradas. Revisar cuotas, condiciones comerciales, RGPD, eliminación de cuentas, revocación y configuración de entornos antes de producción. Identity Platform no se propone inicialmente.

## 5. DA-003 — Persistencia y atomicidad MongoDB

**Estado:** aprobada.

### Decisión

El estado actual de una partida se guarda en un documento `game_sessions`; su historial se almacena en `game_events`. Se evita tanto un historial ilimitado embebido como una colección separada por cada componente del estado.

| Colección | Responsabilidad |
|---|---|
| users | Identidad interna, preferencias y asociación externa; autorización y permisos bajo control del backend |
| characters | Colección global de personajes |
| game_sessions | Estado actual, instancia de personaje, inventario, exploración, combate, reloj y revisión |
| game_events | Historial de acontecimientos paginado |
| action_receipts | Idempotencia de acciones y recuperación de sus resultados |
| adventures | Catálogo de aventuras (DA-006) |
| adventure_versions | Versiones publicadas inmutables (DA-006) |

### Garantías

- Autoguardado después de cada acción aceptada.
- Estado de sesión, acontecimientos generados y recibo de una acción aceptada se persisten atómicamente en una misma transacción.
- Control de concurrencia mediante revisión esperada; una acción obsoleta no debe sobrescribir el estado vigente.
- Cada acción aceptada tiene un identificador único dentro de su sesión. Un reintento con el mismo identificador y payload recupera el resultado original, sin repetir resolución, tiradas, recompensas ni efectos; reutilizarlo con otro payload se rechaza.
- La autorización y la propiedad de la sesión se verifican antes de devolver un recibo existente. Un replay válido se comprueba antes del conflicto por revisión y sigue siendo recuperable si la revisión original ya es anterior a la vigente.
- Los duplicados concurrentes no producen más de una ejecución confirmada; un resultado ya aceptado continúa siendo recuperable tras perder la respuesta.
- Confirmar al cliente únicamente después de confirmar la persistencia.
- Recuperar la última partida guardada sin reconstruirla desde todo el historial.
- MongoDB replica set en desarrollo y despliegue compatible con transacciones en producción.
- No implementar Event Sourcing completo en el MVP.

### Justificación y consecuencias

Permite lecturas rápidas del estado, historial creciente separado, recuperación idempotente y consistencia transaccional. Introduce requisitos de configuración de MongoDB y gestión de conflictos, reintentos y resultados de commit inciertos. El estado embebido sigue sujeto al límite BSON y deberá mantenerse acotado.

La colección `action_receipts` es un refinamiento aprobado de DA-003, no una nueva decisión arquitectónica independiente. En el MVP no se aplicará expiración TTL automática a los recibos.

**Pendiente:** esquemas e índices exactos, formato del fingerprint y del resultado recuperable, mecanismo de coordinación de duplicados en curso, política de reintentos y resolución de resultados de commit inciertos, retención de recibos y eventos, copias de seguridad y configuración concreta de despliegue. Los detalles de implementación requieren revisión; cualquier retención debe preservar la recuperación segura de acciones aceptadas.

## 6. DA-004 — Contrato REST y versionado

**Estado:** aprobada.

### Decisión

REST versionado bajo `/api/v1` para gestionar recursos y un endpoint de comandos para ejecutar acciones dentro de una partida. El backend es la autoridad sobre reglas, estado y acciones disponibles.

Ejemplos orientativos, no contratos definitivos:

```http
GET /api/v1/characters
POST /api/v1/characters
GET /api/v1/adventures
POST /api/v1/sessions
GET /api/v1/sessions/{sessionId}
GET /api/v1/sessions/{sessionId}/events
POST /api/v1/sessions/{sessionId}/actions
```

```json
{
  "actionType": "ATTACK",
  "parameters": { "targetId": "goblin-01", "weaponId": "longsword-01" },
  "expectedRevision": 15,
  "actionId": "unique-action-id"
}
```

### Restricciones

- Validación en tiempo de ejecución de los comandos y parámetros específicos de cada acción.
- Autenticación, autorización, revisión e idempotencia integradas en el flujo.
- Separar DTO públicos, entidades de dominio y modelos de persistencia.
- Devolver estado visible, revisión, acontecimientos visibles y acciones disponibles según corresponda.
- Nunca enviar información secreta al cliente para ocultarla únicamente mediante la interfaz (DF-010).
- El cliente no determina resultados de dados, daños, recompensas ni transiciones autoritativas.

### Justificación y consecuencias

Permite incorporar nuevas acciones sin multiplicar endpoints y centraliza la resolución de juego. Requiere contratos discriminados por tipo de acción y un mecanismo de validación explícito.

**Pendiente:** DTO, catálogo de acciones, errores HTTP, paginación, formato de respuestas, semántica exacta de reintentos y política de evolución de la API.

## 7. DA-005 — Motor de reglas y perfiles OSE

**Estado:** aprobada.

### Decisión

Motor TypeScript puro, modular, con estrategias intercambiables y perfiles declarativos que seleccionan implementaciones y parámetros. No se construirá un lenguaje genérico de programación de reglas para el MVP.

Los módulos podrán incluir dados, atributos, creación de personajes, salvaciones, combate, iniciativa, moral, movimiento, carga, inventario, progresión y recursos. Su alcance efectivo será el definido por los requisitos del MVP.

### Restricciones

- Contratos comunes y estrategias registradas con identificadores y versiones.
- Perfiles validados antes de iniciar una partida; comprobar compatibilidad entre estrategias.
- Cada partida conserva el perfil y las versiones efectivas de sus mecánicas.
- Mantener las implementaciones históricas necesarias; conservar solo el identificador de versión no es suficiente.
- Aleatoriedad inyectable mediante una interfaz de referencia `DiceRoller`; pruebas reproducibles sin depender del azar real.
- El tiempo de juego avanza por acciones, no por el tiempo real de lectura o desconexión (DF-006).
- Sin dependencias de frameworks o persistencia; la capa de aplicación coordina los motores.
- Implementar únicamente las estrategias OSE Classic necesarias para el MVP. No asumir reglas de otras ediciones ni inventar reglas no verificadas.

### Justificación y consecuencias

Equilibra seguridad de tipos, facilidad de pruebas y extensibilidad. Añade el coste de mantener contratos, compatibilidad y versiones de implementaciones.

**Pendiente:** CA ascendente o descendente, iniciativa, carga, muerte, tiempos y demás variantes concretas. El agente OSE Rules Specialist deberá verificar las reglas y sus fuentes. La herencia de perfiles y los nombres exactos de estrategias son propuestas de diseño, no requisitos cerrados.

## 8. DA-006 — Almacenamiento y versionado de aventuras

**Estado:** aprobada.

### Decisión

Git es el origen del contenido oficial; MongoDB es el catálogo de ejecución. Las aventuras oficiales se desarrollan en JSON, se revisan mediante PR y se importan tras validación. En el MVP habrá un importador sencillo, no un editor ni un panel de administración completo.

```text
Git (contenido oficial)
  → Validación e importación
  → MongoDB (adventures / adventure_versions)
  → Capa de aplicación
  → Adventure Engine
```

### Restricciones

- Validar esquemas en tiempo de ejecución, referencias internas y disponibilidad de extensiones versionadas.
- Versiones publicadas inmutables; las correcciones generan versiones nuevas.
- Cada partida fija la versión de aventura y del perfil de reglas al comenzar.
- Conservar las versiones y dependencias requeridas por partidas existentes.
- Publicar JSON compatible sin redesplegar el backend; las nuevas extensiones o cambios de motor sí requieren despliegue.
- No entregar al frontend las definiciones completas con secretos.
- El futuro editor reutilizará la validación y publicación, sin formar parte del MVP.

### Justificación y consecuencias

Combina revisión y trazabilidad Git con publicación desacoplada y soporte futuro para contenido comunitario. Requiere un importador, validación y gestión del ciclo de vida de versiones.

**Pendiente:** esquema JSON y `schemaVersion`, empaquetado, importación idempotente, límites de tamaño, retirada de versiones, permisos de publicación y licencia del contenido.

## 9. DA-007 — Registro de extensiones TypeScript

**Estado:** aprobada.

### Decisión

Registro modular de extensiones universales, temáticas reutilizables y específicas de aventuras oficiales. Todas comparten contratos de registro, validación y ejecución. El MVP utiliza un registro estático compilado con el backend, sin carga dinámica de plugins.

| Categoría funcional | Responsabilidad |
|---|---|
| Condition | Evaluar circunstancias sin modificar el estado |
| Action | Resolver una acción solicitada |
| Effect | Proponer cambios de estado |
| Trigger | Determinar la activación de acontecimientos |

Ejemplo ilustrativo de referencia declarativa:

```json
{
  "extension": "core.has-item",
  "version": "1.0.0",
  "parameters": { "itemId": "ancient-amulet" }
}
```

### Restricciones

- Identificador y versión explícitos, parámetros validados y registro autorizado.
- Ejecución exclusivamente en backend, mediante contexto controlado y resultados validados por el motor.
- Sin acceso directo a MongoDB, modificaciones fuera del flujo autorizado ni peticiones externas arbitrarias.
- Prohibido ejecutar JavaScript o TypeScript arbitrario aportado por usuarios o contenido JSON.
- Conservar implementaciones históricas necesarias y probar cada extensión de forma independiente.
- TypeScript no es un sandbox: aplicar revisión de código, límites de dependencias y pruebas de seguridad.

### Justificación y consecuencias

Permite reutilizar comportamientos sin convertir el motor en un catálogo de excepciones específicas. Introduce la necesidad de mantener un registro y contratos compatibles con versiones anteriores.

**Pendiente:** contratos exactos, ubicación de paquetes, política de versiones, control de ciclos y límites de ejecución. Los ejemplos de extensiones no amplían por sí mismos el alcance del MVP.

## 10. Principios transversales

- Backend autoritativo; frontend limitado a presentación, interacción y estado visible.
- Separación entre contenido inmutable, estado mutable de partida y colección global de personajes.
- Los cambios de estado pasan por un flujo único de validación, resolución y persistencia.
- Pruebas unitarias de motores y extensiones, integración de persistencia y autenticación, contratos de API y pruebas E2E. La estrategia concreta deberá documentarse.
- Validar entradas externas en tiempo de ejecución; no confiar únicamente en los tipos TypeScript.
- Mantener trazabilidad de decisiones, requisitos y cambios mediante Jira y GitHub.
- Los agentes no modifican decisiones aprobadas, inventan reglas OSE, escriben en Jira, hacen push a main ni fusionan PR sin autorización expresa.

## 11. Decisiones de detalle pendientes

| Área | Pendiente |
|---|---|
| Producto | Progresión global de personajes, transferencia de XP/objetos, muerte y partidas persistentes simultáneas |
| Reglas | Variantes concretas OSE Classic y especificaciones verificadas |
| Identidad | Exclusividad de Google, plan Firebase, privacidad y ciclo de vida de cuentas |
| Licencias | Derechos de uso y distribución de reglas y contenido OSE; acceso público a una fuente no implica permiso de reproducción |
| Persistencia | Esquemas, índices, idempotencia, retención y despliegue |
| Contenido | Esquemas, importador y ciclo de vida de versiones |
| API | Contratos, errores y catálogo de comandos |
| Nx y CI/CD | Etiquetas, versiones, herramientas de pruebas, workflows y verificaciones obligatorias |

No tratar estas cuestiones como aprobadas ni resolverlas silenciosamente en los ADR. Architect puede recomendar alternativas y explicar sus consecuencias para revisión humana.

## 12. Próximos entregables de arquitectura

Ubicación propuesta: `docs/architecture/`.

- `architecture-overview.md`: visión general y flujos.
- `project-structure.md`: estructura Nx y responsabilidades.
- `dependency-rules.md`: matriz de dependencias y restricciones verificables.
- `data-model.md`: dominio, persistencia y atomicidad.
- `api-design.md`: contratos y principios de comunicación.
- `security.md`: identidad, autorización, secretos y amenazas.
- `testing-strategy.md`: niveles de pruebas y criterios.
- `content-architecture.md`: contenido, versiones y extensiones.
- `adr/`: ADR individuales, preservando los existentes y su numeración; relacionar cada ADR con su DA correspondiente.

Architect deberá contrastar estos entregables con los documentos funcionales y el estado real del repositorio. Si detecta contradicciones o decisiones faltantes, deberá comunicarlas para aprobación. No iniciar la implementación ni modificar Jira como consecuencia automática de este documento.

## 13. Estado de implementación

Este documento registra decisiones de diseño. No certifica que el monorepo, la infraestructura, la integración continua, los contratos o los motores estén implementados. La documentación técnica y los ADR deberán revisarse antes de preparar las primeras historias técnicas y comenzar el desarrollo.
