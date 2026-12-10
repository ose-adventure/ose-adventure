# ADR-007: Git como origen oficial y MongoDB como catálogo de aventuras

- **Estado:** Aceptado
- **DA relacionada:** DA-006
- **Fecha:** 2026-12-10

## Contexto

El MVP necesita catálogo de aventuras y partidas que retengan la definición exacta usada. El contenido debe revisarse, validarse y mantenerse separado del estado de jugador. No hay editor de aventuras aprobado en el MVP.

## Decisión

Se acepta Git como origen oficial versionado y revisado. Un proceso de importación valida JSON y referencias y publica versiones inmutables en MongoDB (`adventures`, `adventure_versions`). Cada partida referencia una versión concreta. El MVP usa un importador sencillo, no una consola/editor.

## Alternativas consideradas

DA-006 etiqueta una alternativa «C» sin explicar su contenido. Comparaciones generales para esta elaboración: servir siempre contenido directamente desde Git, codificar aventuras como flujos UI o almacenar únicamente una copia mutable en Mongo. No se atribuyen al Product Owner.

## Justificación

Git proporciona historial y revisión de fuentes; MongoDB permite un catálogo de ejecución y versiones fijadas por sesión. La importación desacopla lectura en juego de la estructura de desarrollo.

## Consecuencias positivas

- Cambios revisables antes de publicación.
- El contenido publicado puede consultarse por identidad y versión.
- Una corrección nueva no cambia el significado de una partida existente.
- No se requiere editor para cumplir el MVP.

## Consecuencias negativas

- Hay dos representaciones/almacenamientos que deben mantenerse coherentes.
- Se necesita validador e importador seguro e idempotente.
- Las versiones usadas por sesiones deben conservarse.
- Nuevas extensiones de motor pueden requerir despliegue de backend.

## Restricciones

- Contenido JSON validado en runtime antes de importación.
- No ejecutar código arbitrario desde contenido.
- No sobrescribir una versión publicada con contenido diferente.
- No enviar contenido secreto completo al frontend.
- Regla y derechos de publicación deben verificarse antes de incorporar contenido.

## Riesgos

- Importación parcial o no repetible deja catálogo incoherente.
- Retirar versiones rompe partidas si no se preservan dependencias.
- Confusión entre schemaVersion, versión de aventura y versión de reglas.
- Contenido OSE sin permiso puede producir riesgo de propiedad intelectual.

Mitigación propuesta: validación previa sin efectos, importación atómica/idempotente, referencias separadas de versión y revisión de licencias.

## Decisiones de detalle pendientes

Schema JSON, estructura de archivos, proceso de CI/publicación, autenticación del publicador, límites de tamaño, retirada, assets, licencias y versiones soportadas. No se aprueba editor, marketplace ni publicación comunitaria aquí.

## Trazabilidad

- **RF:** RF-ADV-01, RF-CNT-01 y RF-CNT-02, RT-03 y RT-04.
- **DF:** DF-001, DF-002, DF-010 y DF-012; las modalidades comunitarias quedan fuera del MVP.
- **DA:** DA-006; se integra con DA-005 y DA-007.
