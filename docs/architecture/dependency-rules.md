# Reglas de dependencias

**Estado:** propuesta de restricciones arquitectónicas para DA-001; no se ha implementado configuración ESLint o Nx.

## Dirección de dependencias

Las dependencias deben apuntar hacia contratos y dominio estables. Las aplicaciones y adaptadores son detalles exteriores. No se permiten ciclos.

| Consumidor \ dependencia | `contracts/api` | `game-domain` | `game-engine` | `adventure-engine` | `game-content` | Firebase/Mongo |
|---|---:|---:|---:|---:|---:|---:|
| `apps/web` | Sí | No | No | No | No | No |
| `apps/api` | Sí | Sí | Sí | Sí | Sí | Sí, solo adaptadores |
| `game-domain` | No | — | No | No | No | No |
| `game-engine` | No | Sí | — | No | No | No |
| `adventure-engine` | No | Sí | No | — | No | No |
| `game-content` | No | Evitar; solo tipos de contenido mínimos si es imprescindible | No | Puede validar/compilar contra contrato público de contenido | — | No |
| `contracts/api` | — | No | No | No | No | No |

La tabla expresa límites, no exige importar una biblioteca cuando un contrato simple basta. Si `game-content` depende directamente del motor para validar, hacerlo en la herramienta/importador de servidor, no desde los archivos JSON ni mediante ciclos de código.

## Etiquetas Nx propuestas

Una posible taxonomía, pendiente de decisión de detalle:

- `scope:web`, `scope:api`, `scope:game`, `scope:adventure`, `scope:content`, `scope:contracts`
- `type:app`, `type:feature`, `type:domain`, `type:engine`, `type:data`, `type:contract`, `type:e2e`
- `layer:presentation`, `layer:application`, `layer:domain`, `layer:infrastructure`

Las etiquetas no son configuraciones vigentes. Deben ser mutuamente comprensibles, asignarse a todos los proyectos y reflejar la matriz aprobada antes de definir reglas automatizadas.

## Restricciones recomendadas

Propuesta para futuras reglas `@nx/enforce-module-boundaries` y ESLint:

1. `scope:web` solo puede consumir contratos públicos.
2. `type:domain`, `type:engine` y `type:contract` no pueden depender de infraestructura ni frameworks.
3. `scope:game` no importa `scope:web`, `scope:api` ni persistencia.
4. `scope:content` no importa aplicaciones; solo declara datos validados.
5. `scope:api` puede coordinar dominio, motores, contratos y contenido y conectar adaptadores de infraestructura.
6. Importaciones entre proyectos usan entradas públicas, nunca rutas internas.
7. Denegar ciclos y dependencias de retorno desde infraestructura a dominio.
8. Los imports de secretos o datos internos desde frontend deben rechazarse estructuralmente, no únicamente mediante revisión de UI.

Las reglas y nombres concretos se aprueban al inicializar Nx; no se han generado archivos de configuración en esta tarea.

## Separación de capas

- **Presentación:** Angular representa contratos de respuesta y envía comandos.
- **Aplicación:** NestJS autentica, autoriza, valida, carga agregados, coordina motores y persiste resultados.
- **Dominio:** entidades e invariantes no conocen el transporte o la base de datos.
- **Motores:** reciben entradas validadas y contexto explícito; devuelven resultados, no hacen I/O.
- **Infraestructura:** Firebase Admin, MongoDB/Mongoose y clientes externos se implementan como adaptadores inyectados en el borde del backend.

Aunque NestJS usa inyección de dependencias, no debe convertirse el dominio en una colección de servicios dependientes de Nest.

## Independencia de motores

`game-engine` y `adventure-engine` no deben importar Angular, NestJS, Firebase Admin, Mongoose, SDK MongoDB, HTTP clients, APIs de navegador o procesos. El tiempo y el azar se reciben por interfaces simples. El motor de aventuras no invoca código arbitrario almacenado en JSON; resuelve identificadores contra un registro estático y confiable.

## Contratos públicos y acceso a información

Los contratos API no son entidades de dominio ni esquemas Mongoose. `apps/web` solo consume los contratos y datos que el backend autorice como visibles. No importa contenido completo con secretos, estado oculto, eventos internos o modelos de persistencia. La selección de campos visibles debe ejecutarse en backend antes de serializar.

## Ejemplos

**Válidos**

```text
apps/web -> contracts/api
apps/api -> game-domain
apps/api -> game-engine
apps/api -> adventure-engine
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
apps/web -> game-content (posible exposición de secretos)
game-domain -> apps/api
contracts/api -> Mongoose document
game-content -> ejecutar eval/JavaScript proporcionado por la aventura
```

## Prevención de ciclos

Diseñar primero tipos de dominio y contratos pequeños; usar inversión de dependencias en los adaptadores del backend; evitar barrel exports que reexporten proyectos completos; y comprobar el grafo Nx en CI una vez configurado. No resolver un ciclo introduciendo una biblioteca `shared` sin dueño: dividir la abstracción común solo si existe una responsabilidad estable y justificada.

## Referencias

- Normativa: [architecture-decisions.md](architecture-decisions.md), DA-001, DA-005 y DA-007.
- Estructura: [project-structure.md](project-structure.md).
- Agentes: [../agents/README.md](../agents/README.md).
