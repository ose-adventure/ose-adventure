# ADR-002: Monorepo Nx modular por responsabilidades

- **Estado:** Aceptado
- **DA relacionada:** DA-001
- **Fecha:** 2026-12-10

## Contexto

El producto requiere frontend Angular, backend NestJS y bibliotecas TypeScript de dominio/motores. La arquitectura aprobada establece Nx modular y un monolito modular de backend, sin microservicios. En el repositorio no se encontró aún configuración Nx.

El ADR existente [ADR-001-use-nestjs.md](ADR-001-use-nestjs.md) acepta NestJS para backend, pero no formaliza la decisión de monorepo Nx ni sus límites. Está consolidado en el directorio canónico `docs/architecture/adr/` y se conserva sin cambios.

## Decisión

Se acepta un monorepo Nx organizado por responsabilidades, con `apps/web`, `apps/api`, bibliotecas para dominio, motor de reglas, motor de aventuras, contenido y contratos API; `apps/web-e2e` puede albergar pruebas E2E. El backend se mantiene como monolito modular.

La estructura inicial y responsabilidades se documentan en [project-structure.md](../project-structure.md). Los límites propuestos se detallan en [dependency-rules.md](../dependency-rules.md).

## Alternativas consideradas

El documento normativo DA-001 no desarrolla el contenido de su etiqueta de alternativa «B». En esta elaboración se contrastan, sin afirmar que sean opciones aprobadas:

- repositorios separados por aplicación;
- monolito con todo el código en una única aplicación;
- microservicios con bibliotecas compartidas.

Nx modular es la alternativa aprobada; no se reconstruye retrospectivamente la definición de «B».

## Justificación

Permite compartir TypeScript manteniendo fronteras explícitas, facilitar pruebas y controlar dependencias. El monolito modular evita la complejidad operativa de microservicios durante el MVP.

## Consecuencias positivas

- Un grafo de proyectos y tareas común.
- Contratos y bibliotecas de motores reutilizables con límites.
- CI selectiva y pruebas por proyecto cuando se configure.
- Responsabilidades delimitadas para agentes especializados.

## Consecuencias negativas

- Requiere disciplina de dependencias y reglas automáticas.
- Una configuración Nx mal delimitada puede propagar acoplamiento a todo el workspace.
- El monorepo no constituye una frontera de seguridad ni separa privilegios de ejecución.

## Restricciones

- Dominio y motores no dependen de Angular, NestJS, Firebase Client/Admin SDK o MongoDB.
- `apps/web` puede usar Firebase Client SDK para autenticación, pero no Firebase Admin SDK ni MongoDB.
- Firebase Admin SDK y MongoDB/Mongoose se usan solo desde adaptadores de infraestructura de `apps/api`.
- `game-content` contiene definiciones/datos y no depende directamente de `adventure-engine`; el importador en `apps/api` puede usar ambos.
- La UI consume contratos públicos y no contenido secreto ni modelos internos.
- No crear una biblioteca por cada concepto antes de una necesidad comprobada.
- No permitir ciclos; no introducir una biblioteca `shared` sin responsabilidad concreta.

## Riesgos

- Fronteras solo documentales pueden degradarse sin reglas automatizadas.
- Nombres de proyectos pueden convertirse en contratos accidentales.
- La ausencia de versiones de herramientas impide prescribir configuración concreta.

Mitigación propuesta: acordar etiquetas y restricciones Nx/ESLint al inicializar el workspace y probarlas en CI. Esa configuración no forma parte de este ADR.

## Decisiones de detalle pendientes

Etiquetas, reglas ESLint exactas, layout definitivo de adaptadores, versiones Nx/Angular/TypeScript, configuración de librerías y tareas CI. Deben revisarse contra el estado real al inicializar.

## Trazabilidad

- **RF:** RF-USR-01 a RF-CNT-02 quedan soportados por los componentes descritos; esta DA no añade funcionalidad.
- **DF:** DF-001 a DF-012 como límites de producto; especialmente DF-002 y DF-007 por motores independientes.
- **DA:** DA-001.
- **ADR relacionado:** ADR-001 acepta NestJS; se conserva su identificador, nombre, contenido y estado en la ubicación canónica.
