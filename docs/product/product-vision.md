# Visión del producto — OSE Adventure

Estado: visión aprobada en sus decisiones DF-001 a DF-012. Versión documental 1.0.

## Propósito
Aplicación web pública de aventuras de rol basadas en Old-School Essentials (OSE), para un jugador que controla inicialmente un personaje. Combina librojuego, exploración sandbox y resolución automática de reglas.

## Experiencia objetivo
Crear o seleccionar personaje, elegir aventura, explorar, leer escenas, decidir, resolver reglas, aplicar consecuencias y continuar o alcanzar un desenlace. La visión futura incluye campañas persistentes y contenido de usuarios.

## Principios
- El servidor es autoritativo sobre reglas, tiradas, estado y secretos.
- Separar contenido declarativo, reglas y coordinación narrativa; no exigir cambios de motor para cada aventura.
- Mantener definiciones versionadas separadas del estado de cada partida.
- Favorecer extensibilidad sin implementar anticipadamente todas las modalidades.
- No ejecutar código arbitrario de usuarios.
- Verificar reglas y derechos de publicación antes de incorporar contenido OSE.

## Contexto técnico acordado
Angular, NestJS, TypeScript, MongoDB, GitHub, Jira y Copilot. Monorepo Nx previsto; contratos y arquitectura detallada pendientes de revisión con Architect.

## Gobernanza
Los agentes implementan tareas delimitadas y presentan cambios para revisión humana. No fusionan PR ni modifican Jira sin autorización explícita. Las propuestas de este paquete no sustituyen decisiones aprobadas ni especificaciones verificadas de reglas.

## Éxito inicial
Una experiencia completa de juego individual, desde registro y creación de personaje hasta desenlace y reanudación de partida. Véase `mvp-scope.md`.
