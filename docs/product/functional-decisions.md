# Decisiones funcionales

Estado: aprobadas por el propietario del producto. La aprobación del modelo no implica implementar todas sus variantes en el MVP.

## DF-001 — Experiencia de juego

**Decisión:** Sandbox y narrativa.

Combinar exploración libre con escenas y decisiones.

## DF-002 — Definición de aventuras

**Decisión:** Declarativa con extensiones TypeScript.

Contenido estructurado y extensiones registradas de confianza; nunca ejecutar código arbitrario aportado por usuarios.

## DF-003 — Modelo de mundo

**Decisión:** Independiente y persistente.

Admitir aventuras autónomas y campañas con estado de mundo aislado por campaña.

## DF-004 — Personajes

**Decisión:** Globales con instancias.

Permitir copias independientes y progresión persistente; las reglas de transferencia quedan pendientes.

## DF-005 — Interacción

**Decisión:** Decisiones narrativas y acciones universales.

Validar disponibilidad de acciones según contexto y reglas.

## DF-006 — Tiempo

**Decisión:** Acciones y escalas.

Reloj común de juego; el tiempo real no hace avanzar la partida.

## DF-007 — Reglas

**Decisión:** OSE configurable y extensible.

OSE como sistema base, perfiles versionados y extensiones controladas; no motor multisistema inicial.

## DF-008 — Combate

**Decisión:** Híbrido basado en distancias.

Resolver movimiento y alcance sin exigir cuadrícula; presentación independiente.

## DF-009 — Exploración

**Decisión:** Múltiples modelos.

Permitir nodos, hexágonos y espacios interiores; comenzar por nodos.

## DF-010 — Información

**Decisión:** Selectiva y configurable.

Revelar solo información autorizada; secretos permanecen en servidor.

## DF-011 — Guardado

**Decisión:** Libre, checkpoints e Ironman.

Modalidades configurables; dificultad mecánica independiente.

## DF-012 — Contenido

**Decisión:** Oficial, privado y comunitario.

Publicación futura de usuarios con extensiones autorizadas y moderación.

## Pendientes de aprobación
- Perfil exacto OSE Classic: AAC, iniciativa por bandos, carga básica y muerte a 0 PG son candidatos, no configuración definitiva.
- Restricción de una única partida persistente simultánea por personaje y política de transferencia de XP, objetos y muerte.
- Compatibilidad entre guardado libre, checkpoints y progresión global.
- Catálogo de acciones universales y recursos básicos.
- Clases, opciones de creación y reglas concretas incluidas en la primera versión.
- Licencia, atribuciones y derechos de publicación; marketplace y multijugador no comprometidos.
