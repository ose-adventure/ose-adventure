# Requisitos funcionales

Versión 1.0. Las 27 capacidades del MVP están aprobadas. Los criterios siguientes son propuestas verificables de refinamiento, no especificaciones OSE definitivas ni tickets ya creados.

## Usuarios

Decisiones relacionadas: DF-004.

### RF-USR-01 — Registro y autenticación

**Criterio de aceptación propuesto:** Un usuario puede registrarse, autenticarse y acceder únicamente a sus recursos.

### RF-USR-02 — Colección de personajes

**Criterio de aceptación propuesto:** Puede listar y seleccionar sus personajes propios.

## Personajes

Decisiones relacionadas: DF-004, DF-007.

### RF-CHR-01 — Creación de personajes OSE

**Criterio de aceptación propuesto:** Crear un personaje válido conforme al perfil aprobado; rechazar datos inválidos.

### RF-CHR-02 — Ficha de personaje

**Criterio de aceptación propuesto:** Consultar atributos, nivel, PG y demás valores autorizados actualizados.

### RF-CHR-03 — Inventario y equipamiento

**Criterio de aceptación propuesto:** Consultar y modificar equipo mediante operaciones válidas; impedir cantidades negativas y equipamiento incompatible.

### RF-CHR-04 — Experiencia y subida de nivel

**Criterio de aceptación propuesto:** Aplicar XP y progresión conforme al perfil; reflejar cambios en la ficha de partida.

## Motor de reglas

Decisiones relacionadas: DF-007, DF-008.

### RF-RUL-01 — Motor de dados

**Criterio de aceptación propuesto:** Resolver expresiones admitidas en servidor y permitir aleatoriedad controlada en pruebas.

### RF-RUL-02 — Atributos y modificadores

**Criterio de aceptación propuesto:** Calcular modificadores según reglas verificadas.

### RF-RUL-03 — Tiradas de salvación

**Criterio de aceptación propuesto:** Resolver salvaciones con categoría y valores del perfil.

### RF-RUL-04 — Combate basado en distancias

**Criterio de aceptación propuesto:** Resolver ataques, daño, movimiento y alcance; impedir acciones inválidas.

### RF-RUL-05 — Iniciativa y moral

**Criterio de aceptación propuesto:** Resolver orden y comprobaciones de moral según reglas verificadas.

### RF-RUL-06 — Perfil de reglas OSE Classic

**Criterio de aceptación propuesto:** Vincular la partida a una versión del perfil y aplicar consistentemente sus reglas.

## Motor de aventuras

Decisiones relacionadas: DF-001, DF-002, DF-005, DF-010.

### RF-ADV-01 — Aventuras declarativas JSON

**Criterio de aceptación propuesto:** Validar estructura y referencias antes de habilitar una aventura.

### RF-ADV-02 — Escenas y decisiones

**Criterio de aceptación propuesto:** Mostrar escena y opciones autorizadas; ejecutar transición válida.

### RF-ADV-03 — Condiciones y efectos

**Criterio de aceptación propuesto:** Evaluar condiciones en servidor y aplicar efectos sin dejar cambios parciales ante errores.

### RF-ADV-04 — Registro de extensiones TypeScript

**Criterio de aceptación propuesto:** Resolver únicamente extensiones registradas y parámetros válidos; rechazar tipos desconocidos.

### RF-ADV-05 — Acciones universales básicas

**Criterio de aceptación propuesto:** Ofrecer acciones según contexto y validar su ejecución; catálogo exacto pendiente.

## Exploración

Decisiones relacionadas: DF-006, DF-009.

### RF-EXP-01 — Localizaciones conectadas por nodos

**Criterio de aceptación propuesto:** Desplazarse por conexiones permitidas y actualizar localización.

### RF-EXP-02 — Encuentros aleatorios

**Criterio de aceptación propuesto:** Evaluar encuentros en momentos definidos y resolver resultados según tablas autorizadas.

### RF-EXP-03 — Reloj de juego

**Criterio de aceptación propuesto:** Avanzar tiempo por acciones válidas, no por tiempo real.

### RF-EXP-04 — Gestión básica de recursos

**Criterio de aceptación propuesto:** Actualizar recursos según tiempo y acciones; catálogo y reglas exactas pendientes.

## Partidas

Decisiones relacionadas: DF-003, DF-004, DF-010, DF-011.

### RF-SES-01 — Aventuras independientes

**Criterio de aceptación propuesto:** Iniciar aventura con instancia aislada de personaje y estado propio.

### RF-SES-02 — Guardado automático

**Criterio de aceptación propuesto:** Persistir el resultado de cada acción aceptada sin duplicar efectos por reintentos.

### RF-SES-03 — Recuperación de partidas

**Criterio de aceptación propuesto:** Reanudar el último estado confirmado tras cerrar la aplicación.

### RF-SES-04 — Diario de acontecimientos

**Criterio de aceptación propuesto:** Consultar acontecimientos autorizados en orden; no revelar secretos.

## Contenido

Decisiones relacionadas: DF-002, DF-012.

### RF-CNT-01 — Catálogo de aventuras oficiales

**Criterio de aceptación propuesto:** Listar aventuras oficiales disponibles y permitir seleccionar una compatible.

### RF-CNT-02 — Una aventura original completa de demostración

**Criterio de aceptación propuesto:** Completar una aventura original desde inicio hasta desenlace, ejercitando narrativa, exploración, combate y persistencia.

## Requisitos transversales propuestos
- RT-01: Autorizar cada comando y consulta según propietario y contexto; no confiar en cálculos del cliente.
- RT-02: Filtrar secretos en servidor, incluyendo respuestas de error y diario.
- RT-03: Mantener versiones de contenido y reglas compatibles con partidas existentes.
- RT-04: Validar contenido declarativo y limitar extensiones a código de confianza.
- RT-05: Probar reglas con aleatoriedad controlada, transiciones inválidas y aislamiento entre usuarios.
- RT-06: Evitar pérdidas o duplicaciones ante reintentos y acciones concurrentes.
- RT-07: Clasificar reglas como oficiales verificadas, opcionales, caseras o pendientes; no inventarlas.

## Escenario integral de aceptación propuesto
Dado un usuario autenticado con personaje válido, cuando inicia la aventura de demostración, explora una conexión, resuelve una escena y un encuentro, y cierra y vuelve a abrir la aplicación, entonces recupera el último estado confirmado, conserva las consecuencias locales y puede alcanzar un desenlace. Otro usuario no puede acceder a su partida y el personaje original no cambia por la copia independiente.
