# Alcance del MVP

Estado: aprobado por el propietario del producto.

## Incluido

### Usuarios
- RF-USR-01: Registro y autenticación
- RF-USR-02: Colección de personajes

### Personajes
- RF-CHR-01: Creación de personajes OSE
- RF-CHR-02: Ficha de personaje
- RF-CHR-03: Inventario y equipamiento
- RF-CHR-04: Experiencia y subida de nivel

### Motor de reglas
- RF-RUL-01: Motor de dados
- RF-RUL-02: Atributos y modificadores
- RF-RUL-03: Tiradas de salvación
- RF-RUL-04: Combate basado en distancias
- RF-RUL-05: Iniciativa y moral
- RF-RUL-06: Perfil de reglas OSE Classic

### Motor de aventuras
- RF-ADV-01: Aventuras declarativas JSON
- RF-ADV-02: Escenas y decisiones
- RF-ADV-03: Condiciones y efectos
- RF-ADV-04: Registro de extensiones TypeScript
- RF-ADV-05: Acciones universales básicas

### Exploración
- RF-EXP-01: Localizaciones conectadas por nodos
- RF-EXP-02: Encuentros aleatorios
- RF-EXP-03: Reloj de juego
- RF-EXP-04: Gestión básica de recursos

### Partidas
- RF-SES-01: Aventuras independientes
- RF-SES-02: Guardado automático
- RF-SES-03: Recuperación de partidas
- RF-SES-04: Diario de acontecimientos

### Contenido
- RF-CNT-01: Catálogo de aventuras oficiales
- RF-CNT-02: Una aventura original completa de demostración

## Fuera del MVP
- Campañas persistentes y transferencia de progresión global.
- Hexcrawl, niebla de guerra, mapas espaciales de mazmorra y generación procedural.
- Editor gráfico, contenido privado y comunitario, moderación y valoraciones.
- Perfiles avanzados y configuración de reglas caseras por usuarios.
- Guardado manual, restauración de estados anteriores y checkpoints.
- Perfiles adicionales de transparencia; se propone empezar por información estándar.
- Combate cuadriculado, marketplace y multijugador.

## Interpretación del alcance
Recuperación significa reanudar el último guardado automático, no deshacer acciones. La progresión del MVP se conserva dentro de la instancia independiente; no se transfiere al personaje global. Esta interpretación concreta se propone para evitar duplicaciones y debe validarse antes de implementar. No se presupone que todo OSE Classic esté implementado.

## Criterio de salida propuesto
Todos los requisitos incluidos tienen pruebas de aceptación; la aventura de demostración es jugable de principio a fin; se comprueba persistencia, aislamiento, autorización y reglas verificadas. La publicación pública requiere revisión de licencias y seguridad. CI y revisión humana antes de integrar.
