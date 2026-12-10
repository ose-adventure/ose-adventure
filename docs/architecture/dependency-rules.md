# Reglas de dependencias

**Estado:** propuesta de restricciones arquitectónicas para DA-001; no se ha implementado configuración ESLint o Nx.

## Dirección de dependencias

Las dependencias deben apuntar hacia contratos y dominio estables. Las aplicaciones y adaptadores son detalles exteriores. No se permiten ciclos.

### Dependencias entre proyectos

| Consumidor | Dependencias internas permitidas |
|---|---|
| `apps/web` | `contracts/api` |
| `apps/api` | `contracts/api`, `game-domain`, `game-engine`, `adventure-engine`, `game-content` |
| `game-domain` | Ninguna |
| `game-engine` | `game-domain` |
| `adventure-engine` | `game-domain` |
| `game-content` | Ninguna dependencia de runtime; solo tipos mínimos de `game-domain` si son imprescindibles |
| `contracts/api` | Ninguna |

El importador de `apps/api` puede usar tanto `game-content` como `adventure-engine`; no se permite la dependencia inversa desde `game-content`.

### SDKs externos y persistencia

| Proyecto | Firebase Client SDK | Firebase Admin SDK | MongoDB y bibliotecas de persistencia |
|---|---|---|---|
| `apps/web` | Permitido para autenticación | Prohibido | Prohibido |
| `apps/api` | Prohibido | Permitido solo mediante adaptadores de infraestructura | Permitido solo mediante adaptadores de infraestructura |
| `game-domain` | Prohibido | Prohibido | Prohibido |
| `game-engine` | Prohibido | Prohibido | Prohibido |
| `adventure-engine` | Prohibido | Prohibido | Prohibido |
| `game-content` | Prohibido | Prohibido | Prohibido |
| `contracts/api` | Prohibido | Prohibido | Prohibido |

Google es un proveedor de Firebase Authentication; el cliente envía al backend el Firebase ID token, no un token de Google. `game-content` contiene definiciones y datos oficiales y no depende directamente de `adventure-engine`. El importador coordinado por `apps/api` puede depender de ambos para validar y publicar contenido sin crear un ciclo.

## Etiquetas Nx propuestas

Una posible taxonomía, pendiente de decisión de detalle:

- `scope:web`, `scope:api`, `scope:game`, `scope:adventure`, `scope:content`, `scope:contracts`
- `type:app`, `type:feature`, `type:domain`, `type:engine`, `type:data`, `type:contract`, `type:e2e`
- `layer:presentation`, `layer:application`, `layer:domain`, `layer:infrastructure`

Las etiquetas no son configuraciones vigentes. Deben ser mutuamente comprensibles, asignarse a todos los proyectos y reflejar la matriz aprobada antes de definir reglas automatizadas.

## Restricciones recomendadas

Propuesta para futuras reglas `@nx/enforce-module-boundaries` y ESLint:

1. `scope:web` puede consumir contratos públicos y Firebase Client SDK para autenticación; tiene prohibidos Firebase Admin SDK, MongoDB y bibliotecas de persistencia.
2. `type:domain`, `type:engine` y `type:contract` no pueden depender de infraestructura ni frameworks.
3. `scope:game` no importa `scope:web`, `scope:api` ni persistencia.
4. `scope:content` solo declara datos oficiales; no importa `adventure-engine` ni aplicaciones.
5. `scope:api` puede coordinar dominio, motores, contratos y contenido; solo proyectos/rutas de adaptadores dentro de `apps/api` pueden importar Firebase Admin SDK o MongoDB/Mongoose.
6. Importaciones entre proyectos usan entradas públicas, nunca rutas internas.
7. Denegar ciclos y dependencias de retorno desde infraestructura a dominio.
8. Los imports de secretos o datos internos desde frontend deben rechazarse estructuralmente, no únicamente mediante revisión de UI.

Estas restricciones Nx/ESLint son propuestas coherentes con la matriz. Para hacer cumplir el límite de `apps/api`, las etiquetas o reglas futuras deberán distinguir los adaptadores de infraestructura del resto de la aplicación; no bastará con permitir indiscriminadamente los SDKs a todo el proyecto. Las reglas y nombres concretos se aprueban al inicializar Nx; no se han generado archivos de configuración en esta tarea.

## Separación de capas

- **Presentación:** Angular representa contratos de respuesta, usa Firebase Client SDK para autenticación y envía comandos.
- **Aplicación:** NestJS autentica Firebase ID tokens, autoriza, valida, carga agregados y coordina motores. El importador de contenido en esta capa puede depender de `game-content` y `adventure-engine`.
- **Dominio:** entidades e invariantes no conocen el transporte o la base de datos.
- **Motores:** reciben entradas validadas y contexto explícito; devuelven resultados, no hacen I/O.
- **Infraestructura:** Firebase Admin SDK y MongoDB/Mongoose se implementan como adaptadores inyectados en el borde de `apps/api`; el SDK cliente Firebase permanece en `apps/web`.

Aunque NestJS usa inyección de dependencias, no debe convertirse el dominio en una colección de servicios dependientes de Nest.

## Independencia de motores

`game-engine` y `adventure-engine` no deben importar Angular, NestJS, Firebase Client/Admin SDK, Mongoose, SDK MongoDB, HTTP clients, APIs de navegador o procesos. `game-content` contiene datos y definiciones, y no importa `adventure-engine`; el importador en `apps/api` usa los datos y las capacidades de validación. El tiempo y el azar se reciben por interfaces simples. El motor de aventuras no invoca código arbitrario almacenado en JSON; resuelve identificadores contra un registro estático y confiable.

## Contratos públicos y acceso a información

Los contratos API no son entidades de dominio ni esquemas Mongoose. `apps/web` solo consume los contratos y datos que el backend autorice como visibles. No importa contenido completo con secretos, estado oculto, eventos internos o modelos de persistencia. La selección de campos visibles debe ejecutarse en backend antes de serializar.

## Ejemplos

**Válidos**

```text
apps/web -> contracts/api
apps/api -> game-domain
apps/api -> game-engine
apps/api -> adventure-engine
apps/api/content-importer -> game-content
apps/api/content-importer -> adventure-engine (validación)
apps/api/infrastructure -> Firebase Admin adapter
apps/api/infrastructure -> MongoDB adapter
game-engine -> game-domain
adventure-engine -> game-domain
```

**Inválidos**

```text
game-engine -> @nestjs/common
game-engine -> mongoose
adventure-engine -> Angular
apps/web -> game-engine (resolución autoritativa en cliente)
apps/web -> game-content (importación directa de contenido no publicado)
game-domain -> apps/api
contracts/api -> Mongoose document
game-content -> adventure-engine
game-domain -> Firebase/MongoDB
apps/web -> Firebase Admin/MongoDB
apps/api/application -> Firebase Admin/MongoDB (el acceso se limita a adaptadores)
game-content -> ejecutar eval/JavaScript proporcionado por la aventura
```

## Prevención de ciclos

Diseñar primero tipos de dominio y contratos pequeños; usar inversión de dependencias en los adaptadores del backend; evitar barrel exports que reexporten proyectos completos; y comprobar el grafo Nx en CI una vez configurado. No resolver un ciclo introduciendo una biblioteca `shared` sin dueño: dividir la abstracción común solo si existe una responsabilidad estable y justificada.

## Referencias

- Normativa: [architecture-decisions.md](architecture-decisions.md), DA-001, DA-005 y DA-007.
- Estructura: [project-structure.md](project-structure.md).
- Agentes: [../agents/README.md](../agents/README.md).
