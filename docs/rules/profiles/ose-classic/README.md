# Perfil `ose-classic`

**Estado:** perfil aprobado como línea base inicial; versión propuesta `1.0.0` provisional y no publicada. Véanse [DR-000 a DR-016](../../decisions.md).

## Referencia y alcance

El perfil toma como punto de partida OSE Classic Fantasy y el texto revisado de 2026. El nombre exacto de la referencia editorial aún requiere reconciliación: las publicaciones oficiales consultadas distinguen los libros 2026 Update (equivalentes a los tomos Advanced Fantasy) del futuro OSE Basic Game/Classic. El sitio oficial de reglas ya presenta parte del texto revisado, pero es una referencia básica de contenido reducido. Véase [sources.md](../../sources.md).

Advanced Fantasy está fuera del MVP. La compatibilidad mecánica y el permiso de redistribución son cuestiones independientes. El perfil no incluye material de reglas publicado, tablas o contenido expresivo.

## Subsistemas y comportamientos aprobados

La tabla expresa elecciones del proyecto. «Verificación pendiente» significa que no debe implementarse como regla OSE verificada hasta contar con una especificación y fuente de sección.

| Área | Decisión de perfil | Clasificación/estado de verificación |
|---|---|---|
| CA y ataques | AAC exclusivamente; preservar progresión y modificadores OSE | Elección aprobada; detalles de ataque por verificar |
| Iniciativa | Por bandos; desempate con nuevas tiradas; sin modificadores individuales de Destreza | Elección aprobada; procedimiento/alcance por verificar |
| Características | 3d6 en orden; se permite un intercambio opcional de dos valores | Intercambio `PROJECT_HOUSE_RULE`; procedimiento base por verificar |
| Modificadores y pruebas | Aplicación contextual; reglas específicas antes de pruebas genéricas | Procedimiento genérico pendiente |
| PG iniciales y avance | Procedimientos separados; reglas exactas aprobadas en DR-005/006 | Reroll inicial por clasificar/verificar; tablas por clase por verificar |
| Muerte | Salvación al alcanzar 0 PG o menos; éxito inconsciente y estabilizado | `PROJECT_HOUSE_RULE` |
| Carga | Sistema detallado; moneda (`cn`) como unidad interna | Configuración y representación; valores OSE por verificar |
| Experiencia | Sistema OSE más recompensas de aventura con IDs estables; límite de un nivel por expedición | Recompensas y expedición son adaptaciones; detalles por resolver |
| Clases | Siete clases Classic; raza-como-clase; sin multiclase ni separación raza/clase | Alcance aprobado; progresiones por verificar |
| Salvaciones | Cinco categorías tradicionales y resolución d20 frente a valor objetivo | Categorías y excepciones por verificar |
| Posición y alcance | Posicionamiento híbrido, no requiere cuadrícula; distancias internas | Implementación; métrica y alcance por especificar |
| Tiempo | Reloj de sesión; turnos de 10 minutos y asaltos de 10 segundos | Reloj es detalle de implementación; escalas por verificar |
| Encuentros | Comprobación predeterminada de mazmorra cada dos turnos, 1 en 6; exteriores según procedimiento aplicable | Tablas/configuración del proyecto; procedimientos por verificar |
| Reacciones | Reacción de criaturas con 2d6 y cinco categorías cuando actitud sea incierta | Umbrales y modificadores por verificar; dinámica contextual es extensión |
| Moral | Subsistema opcional activado por defecto | Activación aprobada; disparadores y valores por verificar |

## Clases soportadas

Clérigo, Enano, Elfo, Guerrero, Halfling, Ladrón y Usuario de magia. La implementación comienza por Guerrero; el orden de las demás clases no está aprobado. La lista define alcance MVP, no una tabla de estadísticas autorizada para republicar.

## Comportamientos fuera del perfil inicial

- Advanced Fantasy y multiclase.
- Selección independiente de raza y clase.
- Iniciativa individual.
- Reglas opcionales de armas lentas.
- Entrenamiento obligatorio y recompensas de experiencia por objetos mágicos.
- Contenedores especiales y animales de carga.
- Cuadrícula táctica obligatoria y motor completo de colisiones.

Otras opciones no mencionadas no deben considerarse activadas o desactivadas por inferencia: requieren especificación y decisión aplicable.

## Versionado y compatibilidad

`1.0.0` es provisional hasta publicación formal. Las sesiones deben fijar el identificador y versión del perfil y conservar las implementaciones históricas que necesiten, conforme a DA-005 y ADR-006. No cambiar silenciosamente el comportamiento de versiones publicadas. Una corrección incompatible requiere versión nueva y política de migración aprobada.

## Preguntas pendientes

- Identificar la referencia exacta y el subconjunto oficial 2026/Basic que determina este perfil.
- Resolver las preguntas abiertas de DR-000 a DR-016 antes de escribir especificaciones individuales.
- Verificar cada mecánica con fuente y sección reales.
- Reconciliar DR aprobadas con los pendientes aún enumerados por DF-007 y ADR-006.
- Evaluar derechos de publicación y atribuciones; el acceso público a la referencia no concede permiso de redistribución.

