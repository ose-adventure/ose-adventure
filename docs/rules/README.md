# Base documental de reglas

## Propósito y alcance

Esta carpeta conserva las decisiones de reglas aprobadas, las fuentes consultadas y el método para producir especificaciones verificables de OSE Adventure. No sustituye los requisitos de producto ni las decisiones arquitectónicas, y no convierte por sí sola una decisión aprobada en una mecánica OSE verificada.

La base inicial define el perfil `ose-classic` y consolida DR-000 a DR-016. Las especificaciones individuales se crearán en bloques posteriores. No contiene reglas ejecutables, esquemas de perfil ni texto reproducido de libros.

## Documentos normativos

- [decisions.md](decisions.md): registro autoritativo de decisiones aprobadas DR-000 a DR-016 y sus preguntas abiertas.
- [profiles/ose-classic/README.md](profiles/ose-classic/README.md): composición inicial prevista del perfil, todavía provisional.
- [sources.md](sources.md): referencias consultadas, límites de verificación y cuestiones de licencia.
- [specifications/README.md](specifications/README.md): metodología, clasificación, estados editoriales e índices por dominio.
- [glossary.md](glossary.md): terminología común de reglas.

Los requisitos y el alcance funcional se mantienen en [../product/functional-requirements.md](../product/functional-requirements.md), [../product/functional-decisions.md](../product/functional-decisions.md) y [../product/mvp-scope.md](../product/mvp-scope.md). Las decisiones arquitectónicas y los ADR se mantienen en [../architecture/architecture-decisions.md](../architecture/architecture-decisions.md) y [../architecture/adr/](../architecture/adr/).

## Autoridad y resolución de conflictos

Una decisión DR registra una aprobación explícita del Product Owner; no es evidencia de que todos sus detalles mecánicos coincidan con OSE. Los RF delimitan la capacidad funcional y las DA/ADR establecen fronteras y garantías arquitectónicas. Las reglas documentales no pueden modificar esos documentos.

Se detecta una discrepancia que requiere reconciliación documental: DF-007 aún enumera CA ascendente, iniciativa por bandos, carga y muerte a 0 PG como opciones pendientes; ADR-006 también conserva variantes de reglas como pendientes. Este encargo presenta DR-000 a DR-016 como decisiones ya aprobadas. Este registro las conserva como aprobadas sin editar las fuentes de la discrepancia ni inventar una fecha de aprobación. Product Owner debe confirmar la actualización de la trazabilidad funcional y Architect debe revisar el ADR afectado antes de que la discrepancia se use como criterio de implementación.

También queda por precisar qué publicación o subconjunto oficial constituye exactamente «Classic Fantasy basado en la impresión revisada de 2026». Las publicaciones oficiales consultadas distinguen el 2026 Update de los tomos Advanced Fantasy y el futuro OSE Basic Game del producto Classic. Véase [sources.md](sources.md).

Ante una contradicción:

1. Detener la especificación o implementación afectada.
2. Registrar los documentos, pasajes y efecto práctico de la discrepancia.
3. Remitir decisiones de producto o de reglas al Product Owner; remitir límites o mecanismos arquitectónicos a Architect.
4. No resolver el conflicto mediante una especificación, un cambio de código o una reinterpretación silenciosa.
5. Actualizar los documentos de origen solo con autorización y mantener la trazabilidad de la decisión.

## Flujo de especificación

1. Confirmar el alcance MVP, los RF y las DR aplicables.
2. Identificar la versión exacta del perfil y las fuentes de referencia pertinentes.
3. Verificar mecánicas en fuentes autorizadas. Registrar fuente, sección real y fecha; si no se verifica, marcar `INTERPRETATION_REQUIRED`.
4. Separar componentes `VERIFIED_OSE`, `PROJECT_HOUSE_RULE`, `IMPLEMENTATION_DETAIL` e `INTERPRETATION_REQUIRED`.
5. Documentar entradas, validación, procedimiento, salidas, cambios de estado, excepciones, dependencias, variantes, criterios de aceptación y pruebas deterministas.
6. Solicitar revisión del Product Owner para decisiones de producto/reglas y de Architect para límites, contratos o versiones arquitectónicas.
7. Solicitar revisión de QA sobre escenarios observables, bordes y fallos. No iniciar implementación hasta que la especificación pertinente tenga aprobación explícita.
8. Mantener la versión del perfil de una sesión y no alterar el significado de contenido o reglas publicadas.

La estructura obligatoria de una especificación está en [specifications/README.md](specifications/README.md). Los estados editoriales y las clasificaciones describen dimensiones distintas: por ejemplo, una especificación puede estar `DRAFT` y contener un elemento clasificado `PROJECT_HOUSE_RULE`.

## Responsabilidades

| Rol | Responsabilidad |
|---|---|
| OSE Rules Specialist | Investigar fuentes disponibles, especificar reglas en palabras originales, separar evidencias de decisiones y elevar ambigüedades. No aprueba nuevas decisiones ni inventa reglas. |
| Product Owner | Aprueba decisiones de producto/reglas, resuelve interpretaciones pendientes y confirma cambios al alcance o a decisiones funcionales. |
| Architect | Revisa dependencias, límites de módulos, versionado, autoridad de backend y compatibilidad con DA/ADR; eleva cambios arquitectónicos. |
| Desarrolladores | Implementan únicamente especificaciones aprobadas, en el módulo adecuado y sin atribuir al código autoridad mayor que a la especificación. |
| QA | Convierte criterios aprobados en pruebas observables y deterministas; verifica bordes, entradas inválidas y fallos sin usar servicios externos vivos. |

## Límites de publicación y propiedad intelectual

Las fuentes sirven para verificación, no como permiso de reproducción. La documentación debe usar redacción técnica original, no reproducir prosa, tablas, ilustraciones, descripciones extensas ni contenido de aventuras protegido. La verificación mecánica y el permiso para redistribuir son evaluaciones independientes. Cualquier contenido destinado a publicación requiere revisión de licencia y marcas; no se ofrecen conclusiones legales.

