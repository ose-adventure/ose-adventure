# ADR-006: Motor modular de reglas con perfiles declarativos

- **Estado:** Aceptado
- **DA relacionada:** DA-005
- **Fecha:** 2026-12-10

## Contexto

El MVP contempla reglas de OSE y requiere pruebas deterministas. Perfiles y extensiones permiten variar implementaciones sin convertir la aplicación en un motor multisistema o en un lenguaje genérico.

## Decisión

Se acepta un motor modular en TypeScript puro, independiente de frameworks e infraestructura, con estrategias registradas y perfiles declarativos versionados. Un perfil selecciona identificadores/versions de estrategias y parámetros validados. Cada sesión fija el perfil y las versiones efectivas que utiliza.

La aleatoriedad se inyecta mediante `DiceRoller` (nombre de referencia) y el tiempo de juego avanza por acciones aceptadas. Solo se implementan mecánicas con especificación verificada para el MVP.

## Alternativas consideradas

DA-005 etiqueta una alternativa «C» sin describirla. Se comparan como opciones generales: reglas acopladas a controladores, código de regla arbitrario desde configuración o lógica de reglas solo en el frontend. Estas comparaciones no reconstruyen el significado de la alternativa original.

## Justificación

Separar estrategia, perfil y coordinación permite testear cálculos sin frameworks y conservar el comportamiento usado por sesiones existentes. Los datos declarativos no pueden ejecutar código.

## Consecuencias positivas

- Lógica aislada, reproducible y testeable.
- Perfiles pueden identificar explícitamente estrategias y versiones.
- Backend puede aplicar reglas de manera autoritativa.
- No se introduce lenguaje de programación general para reglas.

## Consecuencias negativas

- Hay que conservar implementaciones antiguas compatibles con partidas.
- Perfiles mal formados o estrategias incompatibles requieren detección anticipada.
- La flexibilidad de perfiles añade coste de validación y mantenimiento.

## Restricciones

- Sin dependencias Angular, NestJS, Firebase, MongoDB, HTTP o APIs de navegador.
- No asumir reglas de D&D u otras ediciones ni rellenar interpretaciones pendientes.
- Registrar fuente factual y especificación del proyecto para cada mecánica.
- Inyectar aleatoriedad y reloj; pruebas de reglas deterministas.
- No sustituir versión de regla de una sesión activa de forma silenciosa.

## Riesgos

- Un perfil declarativo puede seleccionar combinaciones incompatibles.
- Cambiar la semántica de una estrategia puede corromper continuidad histórica.
- Implementar mecánicas no verificadas crea errores de producto y licencias.

Mitigación: validación de perfiles antes de iniciar, identificadores inmutables de versión, fixture de compatibilidad y revisión posterior por OSE Rules Specialist.

## Decisiones de detalle pendientes

CA ascendente/descendente, iniciativa, carga, muerte, tiempos, progresión, clases, catálogo de estrategias, herencia de perfiles, versiones y reglas verificadas. No se aprueban por este ADR; consultar al Product Owner y especialista.

## Trazabilidad

- **RF:** RF-CHR-01 a RF-CHR-04, RF-RUL-01 a RF-RUL-06, RF-EXP-03, RF-EXP-04.
- **DF:** DF-006, DF-007 y DF-008; DF-009 acota exploración inicial a nodos.
- **DA:** DA-005; trabaja con DA-007.
