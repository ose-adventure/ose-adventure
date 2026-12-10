# Estructura propuesta del proyecto

**Estado:** propuesta de organización para DA-001. No corresponde a una configuración Nx ya instalada.

## Estado actual

No se encontraron `nx.json`, `project.json`, `package.json`, aplicaciones ni bibliotecas implementadas. La siguiente estructura orienta la futura inicialización; los nombres no son interfaces públicas definitivas.

## Monorepo propuesto

```text
ose-adventure/
├── apps/
│   ├── api/
│   │   └── src/
│   │       ├── app/
│   │       │   ├── auth/
│   │       │   ├── characters/
│   │       │   ├── adventures/
│   │       │   ├── sessions/
│   │       │   ├── events/
│   │       │   └── content-import/
│   │       ├── infrastructure/
│   │       │   ├── firebase/
│   │       │   └── persistence/mongo/
│   │       └── main.ts
│   ├── web/
│   │   └── src/app/
│   │       ├── auth/
│   │       ├── characters/
│   │       ├── adventure-catalog/
│   │       └── game-session/
│   └── web-e2e/
├── libs/
│   ├── contracts/api/
│   ├── game-domain/
│   ├── game-engine/
│   ├── adventure-engine/
│   └── game-content/
│       ├── adventures/
│       └── rules-profiles/
├── docs/
│   ├── architecture/
│   ├── product/
│   └── rules/
└── .github/
```

Los adaptadores Firebase Admin y MongoDB pertenecen a la infraestructura de `apps/api`, no a las bibliotecas puras. Firebase Client SDK pertenece a `apps/web` para autenticación. `content-import` coordina la lectura de `game-content` y la validación con `adventure-engine`; el paquete de contenido no importa el motor. `apps/web-e2e` puede añadirse como aplicación de pruebas según la configuración Nx elegida; no es una aplicación de producción.

## Responsabilidades y organización interna

| Proyecto | Contenido recomendado | No debe contener |
|---|---|---|
| `apps/web` | Rutas y vistas Angular, formularios, estado de presentación, cliente API tipado, accesibilidad y Firebase Client SDK para autenticación | Firebase Admin SDK, MongoDB, persistencia, resolución autoritativa de reglas, contenido secreto |
| `apps/api` | Módulos NestJS por recurso/funcionalidad, controladores delgados, DTO, casos de uso, guards, importador y adaptadores Firebase Admin/MongoDB | Reglas OSE implementadas dentro de controladores o esquemas; uso directo de SDKs de infraestructura fuera de adaptadores |
| `apps/web-e2e` | Recorridos de usuario y fixtures de aceptación | Lógica de dominio reutilizable |
| `libs/contracts/api` | Tipos públicos de solicitudes y respuestas, discriminadores de comandos | Entidades internas, documentos Mongoose, credenciales |
| `libs/game-domain` | Entidades, value objects, invariantes y cambios de estado independientes | Frameworks, HTTP, Firebase, MongoDB |
| `libs/game-engine` | Estrategias y perfiles de reglas versionados, `DiceRoller` inyectable | NestJS, Angular, persistencia, lectura de contenido externo no validado |
| `libs/adventure-engine` | Esquemas, validación y evaluación declarativa y registro tipado de extensiones | Ejecución de código arbitrario o acceso a la infraestructura |
| `libs/game-content` | Definiciones y datos JSON oficiales versionados, perfiles admitidos y metadatos de fuentes/licencias | Dependencia de `adventure-engine`, validación/publicación coordinadora, estado mutable de partidas o secretos de usuarios |

Los módulos dentro de `apps/api` y `apps/web` comienzan como directorios funcionales. No se recomienda convertir cada entidad o caso de uso en una biblioteca Nx independiente.

## Pruebas y configuración

- Las pruebas unitarias se ubican junto a su biblioteca o módulo, con sufijos `.spec.ts` acordes al runner seleccionado.
- Pruebas de integración de MongoDB y Firebase se ubican en el proyecto correspondiente y usan dependencias aisladas o emuladores aprobados; no acceden a producción.
- Los recorridos E2E pertenecen a `apps/web-e2e`.
- La configuración global Nx, TypeScript, ESLint y herramientas residirá en la raíz y en los proyectos Nx según el generador y versiones que se aprueben. No se especifica aquí una configuración concreta.
- Los datos de aventura se guardan en `libs/game-content/adventures/`; pruebas del contenido deben validar cada paquete y referencias.
- Las estrategias/reglas deben enlazar a una especificación de reglas del proyecto y registrar factual y concisamente su fuente.

## Convenciones de nombres propuestas

- Carpetas de módulos y bibliotecas en `kebab-case`.
- Tipos y clases TypeScript en `PascalCase`; funciones, propiedades y variables en `camelCase`.
- DTO identificados como solicitudes/respuestas o comandos, sin reutilizar modelos de persistencia.
- Identificadores de extensión y contenido explícitos, versionados y estables; evitar derivarlos de nombres de archivo.
- Cada paquete publica una superficie pequeña desde su entrada pública Nx; no importar rutas internas de otro proyecto.

Estas convenciones son propuestas para revisión y no alteran las decisiones aprobadas.

## Extracción de bibliotecas Nx

Extraer un directorio funcional a una biblioteca Nx cuando se cumplan razones observables: responsabilidad cohesionada y estable, uso real por más de un consumidor, frontera de pruebas o despliegue clara, o necesidad concreta de imponer dependencias. No extraer por anticipación cada módulo, entidad o acción.

Antes de extraer, confirmar que la biblioteca mantiene el grafo acíclico y que la separación no duplica DTO ni crea una capa compartida indiscriminada.

## Correspondencia con agentes especializados

| Área | Agente principal | Límite |
|---|---|---|
| Arquitectura, límites Nx y ADR | Architect | Revisa y documenta; no implementa aplicaciones |
| `apps/web` | Frontend Developer | UI, accesibilidad e integración con contratos |
| `apps/api` | Backend Developer | REST, Firebase, autorización y adaptadores |
| `game-engine` | OSE Rules Specialist junto al agente de dominio correspondiente | Solo reglas verificadas y registradas; no inventar interpretaciones |
| `adventure-engine` y `game-content` | Backend/engine según tarea, con revisión Architect | Declarativo, validado y sin código arbitrario |
| Pruebas transversales | QA Engineer | Pruebas independientes, deterministas y de seguridad |

Los roles no sustituyen revisión humana ni autorizan cambios fuera del alcance de una tarea.

## Componentes justificados y fuera del alcance

Las dos aplicaciones y bibliotecas enumeradas cubren los RF del MVP, según [architecture-overview.md](architecture-overview.md). `web-e2e` es infraestructura de verificación del criterio integral, no una funcionalidad. No se proponen aplicación de administración, editor, worker separado, servicio de reglas, aplicación móvil ni paquetes para campañas o contenido comunitario.

## Referencias

- Decisión normativa: [architecture-decisions.md](architecture-decisions.md), DA-001.
- Alcance: [../product/mvp-scope.md](../product/mvp-scope.md).
- Dependencias permitidas: [dependency-rules.md](dependency-rules.md).
