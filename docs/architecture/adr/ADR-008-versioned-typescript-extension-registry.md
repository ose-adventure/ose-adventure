# ADR-008: Registro modular y versionado de extensiones TypeScript

- **Estado:** Aceptado
- **DA relacionada:** DA-007
- **Fecha:** 2026-12-10

## Contexto

Las aventuras declarativas necesitan referencias a comportamientos verificables sin alojar código arbitrario. Se requiere distinguir condiciones, acciones, efectos y disparadores, conservar compatibilidad de contenido y limitar complejidad operativa del MVP.

## Decisión

Se acepta un registro modular de extensiones TypeScript autorizadas, identificadas y versionadas. El MVP utiliza registro estático compilado con backend; extensiones universales, temáticas o específicas usan contratos validados. JSON solo referencia IDs/versiones y parámetros, nunca implementaciones ejecutables.

## Alternativas consideradas

DA-007 etiqueta una alternativa «C» sin detallar su contenido. Opciones generales contrastadas: una rama condicional en el motor por aventura, scripts en los datos y carga dinámica de plugins. No se atribuye esta lista a las alternativas originales del Product Owner.

## Justificación

El registro permite reutilizar comportamiento manteniendo una lista revisable, control de versiones y tipos de parámetros; el registro compilado evita carga dinámica en el MVP.

## Consecuencias positivas

- Extensiones conocidas y auditables.
- Parámetros pueden validarse antes de ejecutar.
- El backend limita acceso al contexto y mantiene autoridad.
- Se evita ejecutar código de autores no confiables.

## Consecuencias negativas

- Añadir implementación nueva requiere revisión y despliegue de backend.
- Mantener versiones antiguas requiere conservar código y dependencias.
- Registro excesivamente genérico puede convertirse en sistema de plugins complejo.

## Restricciones

- No `eval`, carga dinámica o ejecución de TypeScript/JavaScript proporcionado por aventura/usuario.
- TypeScript no se trata como sandbox.
- Extensiones no acceden directamente a MongoDB, red, filesystem o credenciales.
- Condiciones son de solo lectura; efectos pasan por transición validada.
- Imponer límites de evaluación y orden determinista.
- Ninguna extensión convierte contenido privado/comunitario en alcance del MVP.

## Riesgos

- Código registrado puede contener vulnerabilidades o efectos no deterministas.
- Cambio de implementación puede alterar sesiones existentes.
- IDs/versions incoherentes pueden dejar contenido sin ejecutar.

Mitigación propuesta: revisión de cambios y dependencias, tests aislados, contexto mínimo, versión fijada por sesión y pruebas de compatibilidad.

## Decisiones de detalle pendientes

Contratos TypeScript, política semver, organización de módulos, ciclo de vida de versiones, límites de pasos y política de detección de ciclos. No se diseñará un lenguaje de reglas ni sistema de plugins dinámicos.

## Trazabilidad

- **RF:** RF-ADV-03, RF-ADV-04, RF-ADV-05, RT-04 y RT-07.
- **DF:** DF-002, DF-005, DF-007 y DF-012; contenido comunitario queda fuera del MVP.
- **DA:** DA-007; se integra con DA-005 y DA-006.
