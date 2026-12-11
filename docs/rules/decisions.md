# Decisiones de reglas aprobadas

Este registro conserva DR-000 a DR-016 aprobadas según la autorización recibida para esta tarea. No se proporcionó fecha de aprobación, por lo que no se asigna una. **Aprobado** describe el estado de la decisión del proyecto; no certifica que sus mecánicas hayan sido verificadas como OSE.

## Discrepancias documentales detectadas

- [DF-007 y sus pendientes](../product/functional-decisions.md) aún enumeran CA ascendente, iniciativa por bandos, carga y muerte a 0 PG como opciones sin configuración definitiva. DR-001, DR-002, DR-007 y DR-008 recogen ahora elecciones explícitamente aprobadas. La fuente funcional no se modifica en este encargo; Product Owner debe reconciliarla.
- [ADR-006](../architecture/adr/ADR-006-versioned-rules-engine.md) conserva CA, iniciativa, carga y muerte como variantes pendientes. Debe revisarse la trazabilidad arquitectónica, sin modificar el ADR desde este registro.
- La denominación de perfil de DR-000 requiere reconciliación con las fuentes editoriales de 2026 descritas en [sources.md](sources.md).

## DR-000 — Referencia y perfil de reglas

- **Estado:** APPROVED. **Opción aprobada:** B.
- **Contexto:** Se necesita una línea base de reglas, separada de las versiones de perfil de sesiones.
- **Decisión:** El perfil inicial será `ose-classic`, basado en Old-School Essentials Classic Fantasy y en la impresión revisada de 2026. La versión `1.0.0` es provisional hasta publicación formal. Advanced Fantasy no forma parte del MVP. La arquitectura debe permitir perfiles y variantes futuros; las sesiones conservan su versión original.
- **Implicaciones mecánicas:** Las DR siguientes definen la selección de reglas y adaptaciones iniciales; no se infieren mecánicas fuera de ellas.
- **Adaptaciones del proyecto / clasificación:** Identificador, versionado, fijación a sesión y compatibilidad histórica son `IMPLEMENTATION_DETAIL`. La identidad exacta del material «Classic Fantasy revisado 2026» es `INTERPRETATION_REQUIRED`; no clasificarla aún como equivalencia verificada.
- **RF relacionados:** RF-RUL-06; RF-CHR-01 a RF-CHR-04, RF-RUL-01 a RF-RUL-05 y RF-EXP-01 a RF-EXP-04 en cuanto dependan del perfil.
- **Arquitectura:** DA-005; ADR-006; perfil declarativo versionado y fijación de versiones por sesión.
- **Fuentes:** [sources.md](sources.md); el detalle editorial se verificó, no una lista completa de mecánicas.
- **Preguntas abiertas:** ¿Qué libro, suplemento o subsección exacta es la referencia normativa? ¿Qué cambios del 2026 Update se incluyen o excluyen del Classic? ¿Cuándo se publica el perfil definitivo? Licencia independiente.

## DR-001 — Clase de Armadura

- **Estado:** APPROVED. **Opción aprobada:** B.
- **Contexto:** Unificar la representación de CA inicial del MVP.
- **Decisión:** Usar exclusivamente Clase de Armadura Ascendente (AAC). Resolver ataques con d20, bonificador de ataque aplicable y modificadores situacionales; el ataque tiene éxito si el resultado modificado iguala o supera la AAC objetivo, sujeto a excepciones OSE aplicables. No mantener AAC y CA descendente redundantes en estado de ejecución. Una estrategia futura puede admitir CA descendente. Preservar progresión de ataque OSE y modificadores aplicables.
- **Implicaciones mecánicas:** El umbral y excepciones concretas requieren especificación; no se fijan aquí valores ni reglas de resultado natural.
- **Adaptaciones / clasificación:** Seleccionar AAC como modo único es una decisión de perfil aprobada; los detalles del procedimiento OSE y excepciones quedan `INTERPRETATION_REQUIRED`. Evitar un campo CA descendente duplicado es `IMPLEMENTATION_DETAIL`.
- **RF relacionados:** RF-RUL-04, RF-CHR-02.
- **Arquitectura:** DA-005, DA-004; ADR-006.
- **Fuentes:** [sources.md](sources.md); sección mecánica aún no verificada.
- **Preguntas abiertas:** Progresión exacta, modificadores, redondeo y excepciones; reconciliar DF-007 y ADR-006.

## DR-002 — Iniciativa

- **Estado:** APPROVED. **Opción aprobada:** A.
- **Contexto:** Fijar el orden de actuación en combate inicial.
- **Decisión:** Iniciativa por bandos: cada lado opuesto tira 1d6 al inicio de cada asalto; el mayor actúa primero; repetir empates hasta resolverlos. No aplicar modificadores individuales de Destreza. Iniciativa individual queda fuera del MVP; reglas opcionales de armas lentas deshabilitadas inicialmente. Preservar la secuencia de combate OSE aplicable.
- **Implicaciones mecánicas:** No se decide aquí el tratamiento de más de dos bandos, sorpresa ni el orden completo de fases.
- **Adaptaciones / clasificación:** Exclusión de iniciativa individual y reglas de armas lentas es configuración de perfil (`IMPLEMENTATION_DETAIL`). El procedimiento de iniciativa aprobado queda `INTERPRETATION_REQUIRED` hasta contrastarlo con la sección OSE aplicable.
- **RF relacionados:** RF-RUL-05, RF-RUL-04.
- **Arquitectura:** DA-005; ADR-006.
- **Fuentes:** [sources.md](sources.md); sección mecánica aún no verificada.
- **Preguntas abiertas:** Número y agrupación de bandos, sorpresa, secuencia precisa, empates y posibles excepciones; reconciliar DF-007 y ADR-006.

## DR-003 — Generación de puntuaciones de característica

- **Estado:** APPROVED. **Opción aprobada:** A+.
- **Contexto:** Definir asignación de seis puntuaciones al crear personaje.
- **Decisión:** Tirar 3d6 en orden: Fuerza, Inteligencia, Sabiduría, Destreza, Constitución y Carisma. Tras obtener las seis puntuaciones, permitir intercambiar opcionalmente los valores de dos características; solo un intercambio final, reconsiderable antes de confirmar la creación, siempre antes de elegir clase. Conservar valores originales para validación y validar asignación final en backend. Aplicar los ajustes OSE de característica principal que correspondan.
- **Implicaciones mecánicas:** Se conserva la tirada original y una única permuta de dos valores; no se define aquí el esquema de persistencia.
- **Adaptaciones / clasificación:** El intercambio opcional es `PROJECT_HOUSE_RULE` aprobado. Orden, tirada y ajustes a característica principal quedan `INTERPRETATION_REQUIRED` hasta verificar su referencia. Registro y validación backend son `IMPLEMENTATION_DETAIL`.
- **RF relacionados:** RF-CHR-01, RF-RUL-01, RF-RUL-02.
- **Arquitectura:** DA-005; ADR-006; autoridad del backend y aleatoriedad inyectable.
- **Fuentes:** [sources.md](sources.md); procedimiento específico aún no verificado.
- **Preguntas abiertas:** Condiciones excepcionales para repetir creación de personaje.

## DR-004 — Modificadores y pruebas de característica

- **Estado:** APPROVED. **Opción aprobada:** C.
- **Contexto:** Evitar sustituir usos OSE específicos de características por un modificador universal ajeno.
- **Decisión:** Conservar modificadores OSE y sus aplicaciones mecánicas específicas. Aplicar el modificador apropiado a cada regla; las reglas específicas prevalecen sobre pruebas genéricas. Admitir pruebas genéricas solo cuando no exista una regla más específica. No introducir por defecto bonificadores de competencia ni CD de D&D 5e como mecánicas OSE.
- **Implicaciones mecánicas:** Cada aplicación de modificador se documentará en su especificación particular.
- **Adaptaciones / clasificación:** Prioridad de regla específica sobre comprobación genérica es una convención de resolución del proyecto pendiente de especificación. La prueba genérica, su procedimiento y ámbito son `INTERPRETATION_REQUIRED`.
- **RF relacionados:** RF-RUL-02, RF-CHR-01.
- **Arquitectura:** DA-005; ADR-006.
- **Fuentes:** [sources.md](sources.md); tablas y usos concretos no verificados.
- **Preguntas abiertas:** Procedimiento exacto de prueba genérica, situaciones en que procede y modificadores aplicables.

## DR-005 — Puntos de golpe iniciales

- **Estado:** APPROVED. **Opción aprobada:** B.
- **Contexto:** Establecer los PG iniciales durante creación de personaje.
- **Decisión:** Tirar el Dado de Golpe de la clase seleccionada. Repetir resultados naturales de 1 o 2 hasta obtener al menos 3. Aplicar después el modificador de Constitución pertinente. Los PG máximos iniciales no pueden ser inferiores a 1. Resolver en backend. Esta regla solo aplica a creación inicial, no automáticamente a subidas de nivel posteriores.
- **Implicaciones mecánicas:** El orden y el límite mínimo se mantienen tal como fueron aprobados; no se extiende el reroll a avance de nivel.
- **Adaptaciones / clasificación:** La clasificación del reroll entre `VERIFIED_OSE` y `PROJECT_HOUSE_RULE` queda `INTERPRETATION_REQUIRED` hasta cotejar la referencia. El mínimo y cálculo también requieren especificación. Resolución backend es `IMPLEMENTATION_DETAIL`.
- **RF relacionados:** RF-CHR-01, RF-CHR-02, RF-RUL-01, RF-RUL-02.
- **Arquitectura:** DA-005; ADR-006.
- **Fuentes:** [sources.md](sources.md); verificación explícitamente pendiente.
- **Preguntas abiertas:** ¿Coincide el reroll repetido con la edición de referencia o debe quedar clasificado como adaptación casera?

## DR-006 — Avance de puntos de golpe

- **Estado:** APPROVED. **Opción aprobada:** A.
- **Contexto:** Separar avance posterior de la regla de PG iniciales.
- **Decisión:** Usar los Dados de Golpe y progresión de cada clase; aplicar modificadores de Constitución cuando OSE lo requiera; los aumentos por Dados de Golpe tienen mínimo 1. No repetir resultados naturales de 1 o 2 al subir de nivel. Usar aumentos fijos específicos de clase en niveles superiores cuando correspondan, sin modificar por Constitución salvo requisito explícito de referencia. Respetar máximos de nivel por clase. Resolver avance en backend.
- **Implicaciones mecánicas:** No definir tablas de clase en este documento. Cambios permanentes de Constitución y su efecto en PG existentes requieren especificación posterior.
- **Adaptaciones / clasificación:** Las reglas de progresión y sus aplicaciones por clase quedan `INTERPRETATION_REQUIRED` hasta el cotejo; conservación y aplicación del resultado en backend son `IMPLEMENTATION_DETAIL`.
- **RF relacionados:** RF-CHR-04, RF-CHR-02.
- **Arquitectura:** DA-005, DA-003; ADR-006.
- **Fuentes:** [sources.md](sources.md); progresiones de clase no verificadas.
- **Preguntas abiertas:** Efecto de cambios permanentes de Constitución sobre PG existentes; tablas y máximos por clase a verificar.

## DR-007 — Muerte e incapacitación

- **Estado:** APPROVED. **Opción aprobada:** C.
- **Contexto:** Definir el resultado al alcanzar 0 PG o menos y separar mecánica de narrativa.
- **Decisión:** Al llegar a 0 PG o menos, realizar una salvación contra muerte. Con éxito, el personaje queda inconsciente y estabilizado; con fallo, muere inmediatamente. El éxito no garantiza sobrevivir a criaturas hostiles o amenazas ambientales. Puede haber consecuencias narrativas propias de la aventura. El motor de reglas determina condición mecánica y el motor de aventuras coordina consecuencias narrativas.
- **Implicaciones mecánicas:** Esta regla no se equipara a reglas opcionales de OSE sobre el umbral de muerte.
- **Adaptaciones / clasificación:** Es `PROJECT_HOUSE_RULE` aprobada. La selección de la categoría de salvación y el procedimiento exacto son `INTERPRETATION_REQUIRED`; condiciones de sesión y narrativa deben seguir DA-005/DA-006.
- **RF relacionados:** RF-RUL-03, RF-CHR-02, RF-SES-02, RF-ADV-03.
- **Arquitectura:** DA-005, DA-006; ADR-006, ADR-008.
- **Fuentes:** [sources.md](sources.md); no se usa una regla opcional OSE como sustituto.
- **Preguntas abiertas:** Recuperación de inconsciencia; daño adicional; consecuencia predeterminada sin resolución narrativa; interacción con curación y otros efectos excepcionales. Reconciliar DF-007 y ADR-006.

## DR-008 — Carga

- **Estado:** APPROVED. **Opción aprobada:** C.
- **Contexto:** Determinar peso y movimiento según equipo y tesoro.
- **Decisión:** Usar el sistema detallado de carga OSE y la moneda (`cn`) como unidad interna de peso. Definiciones de equipo aportan sus pesos aplicables; monedas y tesoros cuentan; inventario calcula el peso automáticamente; movimiento depende de umbrales OSE aplicables. No añadir por defecto una capacidad de carga modificada por Fuerza. Contenedores especiales y animales de carga se posponen; perfiles futuros pueden usar otras estrategias. Backend autoritativo.
- **Implicaciones mecánicas:** Sin pesos, umbrales ni excepciones incorporados en este registro.
- **Adaptaciones / clasificación:** Cálculo automático y unidad canónica son `IMPLEMENTATION_DETAIL`; el sistema de referencia debe verificarse por tabla/sección antes de especificar.
- **RF relacionados:** RF-CHR-03, RF-RUL-04, RF-EXP-04.
- **Arquitectura:** DA-005; ADR-006; estado autoritativo en backend.
- **Fuentes:** [sources.md](sources.md); pesos/umbrales no verificados en esta revisión.
- **Preguntas abiertas:** Pesos de equipo, umbrales de movimiento, excepciones, límites y redondeo; reconciliar DF-007 y ADR-006.

## DR-009 — Experiencia y avance

- **Estado:** APPROVED. **Opción aprobada:** B.
- **Contexto:** Conservar avance OSE y permitir recompensas definidas por aventura sin duplicados.
- **Decisión:** Mantener sistema de experiencia OSE y modificadores de característica principal y requisitos de avance por clase que correspondan. Las fuentes pueden incluir criaturas derrotadas, tesoro recuperado, exploración, logros narrativos y objetivos de aventura. Recompensas definidas por aventura tienen identificadores estables y no se cobran duplicadas. Consolidar experiencia acumulada en ubicaciones seguras elegibles. Máximo un nivel por expedición. Guardar, desconectar o cerrar la aplicación no finaliza una expedición. No incluir por defecto entrenamiento obligatorio ni experiencia por objetos mágicos en el perfil inicial.
- **Implicaciones mecánicas:** «Experiencia pendiente» y «consolidada» es una propuesta de implementación, no un contrato de datos aprobado.
- **Adaptaciones / clasificación:** Las recompensas mecánicas definidas por aventura y la semántica digital de expedición son adaptaciones aprobadas del proyecto (`PROJECT_HOUSE_RULE`); la identificación estable y la prevención técnica de duplicados son `IMPLEMENTATION_DETAIL`. El sistema OSE de experiencia, sus fuentes base y modificadores quedan `INTERPRETATION_REQUIRED` hasta verificarlos. El máximo de un nivel por expedición es una decisión de perfil aprobada, con límites exactos por resolver.
- **RF relacionados:** RF-CHR-04, RF-ADV-03, RF-SES-02.
- **Arquitectura:** DA-003, DA-005, DA-006; ADR-004, ADR-006, ADR-008.
- **Fuentes:** [sources.md](sources.md); cálculo OSE y clase aún requieren verificación.
- **Preguntas abiertas:** Exceso al alcanzar límite de avance; reparto entre aliados; experiencia pendiente al morir; límites de expedición y lugar seguro; modificadores de característica principal en recompensas personalizadas.

## DR-010 — Clases de personaje

- **Estado:** APPROVED. **Opción aprobada:** B.
- **Contexto:** Delimitar las clases de personaje del perfil MVP.
- **Decisión:** Admitir las siete clases de OSE Classic: Clérigo, Enano, Elfo, Guerrero, Halfling, Ladrón y Usuario de magia. El MVP cubre progresión completa, límites de nivel y datos de clase aplicables: Dados de Golpe, progresión de ataque, salvaciones, capacidades, restricciones de equipo y conjuros. Usar modelo clásico de raza-como-clase. No separar raza/clase ni incluir multiclase en MVP. Advanced Fantasy queda fuera. Empezar la implementación por Guerrero, sin reducir alcance de clases aprobado; el orden del resto no está aprobado.
- **Implicaciones mecánicas:** Los datos y progresiones se especificarán uno a uno; no copiar tablas protegidas.
- **Adaptaciones / clasificación:** Alcance y orden de implementación Guerrero son decisiones de producto/proyecto (`IMPLEMENTATION_DETAIL`); clase, capacidades y progresiones quedan `INTERPRETATION_REQUIRED` hasta verificarse en la fuente aplicable.
- **RF relacionados:** RF-CHR-01 a RF-CHR-04, RF-RUL-02, RF-RUL-03, RF-RUL-05, RF-RUL-06.
- **Arquitectura:** DA-005, DA-006; ADR-006.
- **Fuentes:** [sources.md](sources.md); fuentes oficiales consultadas describen opciones Classic y Basic Play, pero no se verificó el conjunto de progresiones.
- **Preguntas abiertas:** Orden de implementación del resto de clases; fuente exacta para conjunto Classic de 2026 y límites por clase.

## DR-011 — Tiradas de salvación

- **Estado:** APPROVED. **Opción aprobada:** A.
- **Contexto:** Fijar categorías y autoridad de resolución de salvaciones.
- **Decisión:** Usar cinco categorías: muerte o veneno; varitas; parálisis o petrificación; ataques de aliento; conjuros, varas o bastones. Tirar 1d20, aplicar modificadores pertinentes y tener éxito cuando el resultado iguala o supera el valor aplicable. Usar valores de clase/nivel o definición de criatura. El efecto originador determina la categoría y sus consecuencias. DR-007 usa la categoría contra muerte. Resolver en backend y respetar el perfil de visibilidad.
- **Implicaciones mecánicas:** No se fijan aquí excepciones de tirada natural ni procedimientos de criaturas.
- **Adaptaciones / clasificación:** Categorías, terminología exacta, excepciones, modificadores y resolución de criaturas siguen `INTERPRETATION_REQUIRED` hasta verificación. Autoridad backend y filtrado de resultados son `IMPLEMENTATION_DETAIL`.
- **RF relacionados:** RF-RUL-03, RF-CHR-01, RF-CHR-04, RF-ADV-03.
- **Arquitectura:** DA-005, DA-004; ADR-006.
- **Fuentes:** [sources.md](sources.md); categorías y tablas aún no verificadas.
- **Preguntas abiertas:** Nombres exactos por edición, excepciones naturales, modificadores y reglas de criatura.

## DR-012 — Distancias y posicionamiento de combate

- **Estado:** APPROVED. **Opción aprobada:** C.
- **Contexto:** Representar combate sin exigir cuadrícula táctica.
- **Decisión:** Usar posicionamiento híbrido: posiciones internas bidimensionales y distancias numéricas; pies como unidad interna propuesta. Aplicar convenciones de distancia exterior OSE cuando correspondan. Combate cuerpo a cuerpo normalmente a 5 pies o menos; alcance de armas y conjuros según reglas pertinentes. Representar cobertura contextualmente, ofrecer interfaz abstracta, no exigir cuadrícula ni implementar inicialmente colisiones completas. Mantener posible integración futura de mapas. Backend valida movimiento y combate.
- **Implicaciones mecánicas:** El algoritmo de distancia, forma del espacio y las convenciones exteriores no quedan definidos por esta decisión.
- **Adaptaciones / clasificación:** Coordenadas internas, pies canónicos, interfaz sin cuadrícula y cobertura contextual son `IMPLEMENTATION_DETAIL` o adaptación de presentación. Alcance y umbral de cuerpo a cuerpo necesitan fuente y especificación.
- **RF relacionados:** RF-RUL-04, RF-EXP-01, RF-ADV-05.
- **Arquitectura:** DA-005, DA-004, DA-006; ADR-005, ADR-006.
- **Fuentes:** [sources.md](sources.md); procedimientos espaciales no verificados.
- **Preguntas abiertas:** Métrica de distancia, movimiento, cobertura, retirada/persecución, áreas de efecto y conversiones exteriores.

## DR-013 — Tiempo y movimiento de exploración

- **Estado:** APPROVED. **Opción aprobada:** C.
- **Contexto:** Coordinar escalas temporales de combate, exploración y acciones narrativas.
- **Decisión:** Un reloj autoritativo por sesión, tiempo interno en segundos enteros, asaltos de combate de 10 segundos y turnos de exploración de 10 minutos. Preservar requisitos OSE de descanso aplicables tras cinco turnos de exploración. Movimiento depende de velocidad, carga y condiciones. Conexiones de nodos pueden indicar distancia/duración; acciones narrativas pueden declarar duraciones configurables. Tiempo real y desconexión no avanzan el juego. Consumo de recursos automático; admitir eventos basados en tiempo; backend autoritativo.
- **Implicaciones mecánicas:** La escala interna y duraciones narrativas configurables son decisiones técnicas/proyecto, no reglas OSE por sí mismas.
- **Adaptaciones / clasificación:** Reloj en segundos, no avance por tiempo real y duraciones configurables son `IMPLEMENTATION_DETAIL`. Turnos, asaltos, descanso y procedimientos temporales deben verificarse.
- **RF relacionados:** RF-EXP-01 a RF-EXP-04, RF-SES-02, RF-SES-03.
- **Arquitectura:** DF-006; DA-005, DA-003; ADR-004, ADR-006.
- **Fuentes:** [sources.md](sources.md); escalas y descanso no verificados en esta revisión.
- **Preguntas abiertas:** Acumulación de acciones parciales, redondeo de movimiento, registro temporal completo de encuentros, movimiento por zonas conocidas, penalizaciones de descanso, interrupciones y transición de escalas.

## DR-014 — Encuentros aleatorios

- **Estado:** APPROVED. **Opción aprobada:** C.
- **Contexto:** Admitir procedimientos OSE y encuentros declarativos de aventura.
- **Decisión:** Como valores configurables predeterminados, comprobar encuentros de mazmorra cada dos turnos de exploración con probabilidad 1 en 6; exteriores siguen procedimientos OSE aplicables. Admitir tablas declarativas ponderadas, frecuencia/probabilidad configurables y modificadores contextuales. Permitir encuentros hostiles/no hostiles y eventos ambientales/narrativos de aventura; no escalar automáticamente por nivel. Resolver comprobación y selección en backend, respetando visibilidad.
- **Implicaciones mecánicas:** La ponderación, extensiones de eventos y parámetros configurables no sustituyen procedimientos fuente no verificados.
- **Adaptaciones / clasificación:** Tablas ponderadas y eventos ambientales/narrativos adicionales son extensiones del proyecto (`PROJECT_HOUSE_RULE` cuando cambien resultados mecánicos; `IMPLEMENTATION_DETAIL` para su representación declarativa). La frecuencia y probabilidad de mazmorra aprobadas quedan `INTERPRETATION_REQUIRED` hasta corroborarse contra la sección exacta.
- **RF relacionados:** RF-EXP-02, RF-RUL-01, RF-ADV-01, RF-ADV-03.
- **Arquitectura:** DA-005, DA-006, DA-004; ADR-006 a ADR-008.
- **Fuentes:** [sources.md](sources.md); secciones de encuentro no verificadas.
- **Preguntas abiertas:** Acciones largas interrumpidas; simultaneidad de comprobaciones; persistencia de intervalos; encuentros durante descanso; transiciones entre entornos y comprobaciones contextuales extra.

## DR-015 — Reacciones de criaturas

- **Estado:** APPROVED. **Opción aprobada:** C.
- **Contexto:** Evitar convertir automáticamente cada encuentro en combate.
- **Decisión:** Usar procedimiento de reacción OSE cuando la actitud no sea conocida; tirar 2d6 cuando se requiera; conservar cinco categorías originales y aplicar modificadores de Carisma cuando OSE lo indique. Admitir modificadores contextuales configurables y reacciones predeterminadas justificadas por circunstancias. La actitud puede cambiar durante el encuentro y pueden hacerse nuevas tiradas cuando cambien circunstancias relevantes, evitando repeticiones ilimitadas sin cambios significativos. Persistir actitud y resolver en backend con visibilidad según perfil.
- **Implicaciones mecánicas:** No se incluyen umbrales ni nombres de categorías sin consulta directa de la fuente.
- **Adaptaciones / clasificación:** Modificadores contextuales declarativos y cambios dinámicos son extensiones aprobadas del proyecto (`PROJECT_HOUSE_RULE` cuando cambien resultados mecánicos; `IMPLEMENTATION_DETAIL` para su representación). El procedimiento, las categorías y los modificadores OSE quedan `INTERPRETATION_REQUIRED`; la restricción contra repetir sin cambio significativo es una política del proyecto que requiere criterio operativo.
- **RF relacionados:** RF-RUL-05, RF-EXP-02, RF-ADV-03.
- **Arquitectura:** DA-005, DA-006, DA-004; ADR-006 a ADR-008.
- **Fuentes:** [sources.md](sources.md); procedimiento y categorías no verificados.
- **Preguntas abiertas:** Umbrales oficiales, terminología de categorías, aplicación de Carisma y especificación de circunstancias que justifican una nueva tirada.

## DR-016 — Moral

- **Estado:** APPROVED. **Opción aprobada:** C.
- **Contexto:** Usar el subsistema opcional de moral para criaturas aplicables.
- **Decisión:** Activar por defecto la moral OSE opcional. Tirar 2d6 para comprobaciones aplicables y usar moral base de la criatura. Preservar disparadores originales; permitir disparadores declarativos extra y modificadores contextuales. No acumular una puntuación automática de moral ni hacer comprobaciones ordinarias a personajes jugadores. Aplicar a enemigos, aliados y seguidores elegibles. Resolver fallos mediante consecuencias contextuales como huida o rendición; admitir negociación narrativa. Registrar comprobaciones completadas para evitar repeticiones innecesarias. Integrar resolución de encuentro con elegibilidad de experiencia DR-009. Backend autoritativo y visibilidad según perfil.
- **Implicaciones mecánicas:** Disparadores, límites, modificadores y consecuencias se especificarán sin reproducir bloques de criaturas.
- **Adaptaciones / clasificación:** Disparadores adicionales y negociación narrativa son extensiones aprobadas del proyecto (`PROJECT_HOUSE_RULE` cuando cambien resultados mecánicos; `IMPLEMENTATION_DETAIL` para su representación). La activación predeterminada es elección de perfil. El procedimiento de 2d6, disparadores originales y valores de criatura quedan `INTERPRETATION_REQUIRED` hasta su verificación.
- **RF relacionados:** RF-RUL-05, RF-EXP-02, RF-CHR-04, RF-ADV-03.
- **Arquitectura:** DA-005, DA-006, DA-004; ADR-006 a ADR-008.
- **Fuentes:** [sources.md](sources.md); reglas de moral no verificadas por sección en esta revisión.
- **Preguntas abiertas:** Disparadores oficiales, valores extremos, límites de éxito, reglas de seguidores y modificadores aplicables.

