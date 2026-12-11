# Especificaciones de reglas

## Propósito y estado

Este árbol es scaffolding organizativo para especificaciones futuras. Sus índices no son especificaciones individuales ni aprueban reglas. Las decisiones de base están en [../decisions.md](../decisions.md); el perfil inicial en [../profiles/ose-classic/README.md](../profiles/ose-classic/README.md).

## Identificadores

Usar familias estables e independientes de la versión documental:

- `RULE-CORE-XXX`: reglas transversales y resolución común.
- `RULE-CHR-XXX`: creación, características, clases y progresión.
- `RULE-CMB-XXX`: combate.
- `RULE-EXP-XXX`: exploración, tiempo y encuentros.
- `RULE-EQP-XXX`: inventario, equipo y carga.
- `RULE-MAG-XXX`: magia.

`RULE-MAG` es una extensión organizativa para el alcance aprobado de siete clases; no incorpora reglas adicionales. Los identificadores no se reutilizan ni cambian cuando se publica una nueva versión de la especificación.

## Clasificación y estado editorial

Clasificar cada componente mecánico, no necesariamente el documento entero:

- `VERIFIED_OSE`: cotejado de forma independiente con fuente y sección aplicables.
- `PROJECT_HOUSE_RULE`: cambio mecánico aprobado explícitamente para el proyecto.
- `IMPLEMENTATION_DETAIL`: representación técnica que no afirma una regla OSE.
- `INTERPRETATION_REQUIRED`: fuente o decisión insuficiente/ambigua.

El estado editorial es independiente:

- `DRAFT`: elaboración sin revisión completa.
- `IN_REVIEW`: revisión solicitada.
- `APPROVED`: aprobación explícita del Product Owner para la especificación.
- `CURRENT`: versión aprobada actualmente aplicable al perfil.
- `SUPERSEDED`: reemplazada por otra versión identificada.

No marcar una especificación como `APPROVED` o `CURRENT` por derivación de una DR aprobada. No usar `VERIFIED_OSE` solo porque la mecánica figure en un prompt, resumen, wiki no oficial o decisión del proyecto.

## Estructura requerida

Cada especificación individual debe incluir:

1. Identificador y nombre estable.
2. Estado editorial y fecha de cambios cuando estén realmente disponibles.
3. Clasificación de cada componente relevante.
4. Perfil y versión aplicables.
5. DR relacionadas y requisitos funcionales existentes.
6. Referencias de fuente: título, sección/encabezado, URL o referencia local y fecha comprobada.
7. Precondiciones.
8. Entradas y validación de entradas.
9. Procedimiento de resolución en pasos inequívocos.
10. Salidas y cambios de estado.
11. Casos excepcionales y errores explícitos.
12. Dependencias con otras especificaciones y componentes.
13. Variantes configurables y valores del perfil.
14. Ejemplos originales, no copiados de fuentes.
15. Criterios de aceptación verificables.
16. Casos deterministas de prueba, incluidos límites, entradas inválidas y fallos.
17. Preguntas sin resolver.
18. Consideraciones de licencia, atribución y marcas.

## Alineación arquitectónica

Las especificaciones deben mantener reglas puras de infraestructura, aleatoriedad y tiempo controlables, autoridad del backend, entrada validada, proyecciones que protegen estado oculto y separación entre resolución mecánica y coordinación narrativa. La aventura puede solicitar una regla mediante contenido declarativo; no puede sustituir la autoridad de `game-engine` ni ejecutar código no registrado.

Referencias normativas: [DA-005 a DA-007](../../architecture/architecture-decisions.md), [ADR-006](../../architecture/adr/ADR-006-versioned-rules-engine.md), [ADR-007](../../architecture/adr/ADR-007-git-source-mongodb-adventure-catalog.md), [ADR-008](../../architecture/adr/ADR-008-versioned-typescript-extension-registry.md) y [estrategia de pruebas](../../architecture/testing-strategy.md).

## Índices por dominio

- [Core](core/README.md)
- [Personajes](character/README.md)
- [Combate](combat/README.md)
- [Exploración](exploration/README.md)
- [Equipo](equipment/README.md)
- [Magia](magic/README.md)

