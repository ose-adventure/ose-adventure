# ADR-003: Firebase Authentication para identidad

- **Estado:** Aceptado
- **DA relacionada:** DA-002
- **Fecha:** 2026-12-10

## Contexto

El MVP requiere registro/autenticación y acceso a recursos propios (RF-USR-01, RF-USR-02). DA-002 aprueba Firebase Authentication con Google como proveedor principal. NestJS debe autorizar recursos y MongoDB conserva el perfil de dominio.

## Decisión

Se acepta delegar autenticación a Firebase Authentication. Angular obtiene un ID token y NestJS verifica el token mediante Firebase Admin SDK. El sistema mantiene un `UserId` interno independiente de Firebase y asocia la identidad verificada por proveedor e identificador externo. La creación del perfil interno en primer acceso es idempotente.

Firebase no sustituye MongoDB ni NestJS; Firestore queda fuera del diseño inicial.

## Alternativas consideradas

El registro DA-002 etiqueta una alternativa «B» sin describirla. En esta elaboración se comparan como opciones generales, no como reconstrucción de esa alternativa: autenticación propia y otro proveedor administrado. No se afirma que se hayan evaluado o rechazado por el Product Owner.

## Justificación

Reduce la necesidad de implementar y mantener contraseñas y aprovecha la integración con Google, conservando la autorización y los datos del juego en el backend propio.

## Consecuencias positivas

- Delegación de autenticación y ciclo básico de credenciales.
- El dominio y las relaciones de juego usan identidad interna desacoplada.
- El backend permanece como autoridad de autorización.

## Consecuencias negativas

- Dependencia operativa y comercial de un proveedor externo.
- Configuración, cuotas, disponibilidad, privacidad y migración de identidad requieren gestión.
- Las credenciales administrativas son un secreto de alto impacto.

## Restricciones

- Google es proveedor principal aprobado, no necesariamente el único.
- No vincular identidades solo por correo.
- Verificar firma, emisor, audiencia y expiración del ID token.
- No confiar en claims o roles editables desde Angular.
- No guardar credenciales administrativas en el repositorio, logs o bundle web.
- Perfil interno creado idempotentemente y con identidad externa única.

## Riesgos

- Vinculación incorrecta de cuentas puede exponer recursos de otro usuario.
- Credenciales de servicio filtradas permiten abuso del proyecto Firebase.
- Límites o plan comercial pueden ser insuficientes para la publicación.
- Eliminación de cuenta y sus datos puede quedar inconsistente sin política definida.

Mitigaciones propuestas: índice único de identidad externa, mínimo privilegio, separación de proyectos por entorno, credenciales administradas y pruebas de autorización y alta concurrente.

## Decisiones de detalle pendientes

No están aprobados: exclusividad de Google, plan Spark u otro plan, proveedores adicionales, flujo de cookies vs bearer, revocación, borrado de cuenta, región, cuotas y análisis RGPD. Revisar antes de producción.

## Trazabilidad

- **RF:** RF-USR-01, RF-USR-02; RT-01.
- **DF:** DF-004 (propiedad de personajes).
- **DA:** DA-002; interactúa con DA-003 y DA-004.
- **ADR:** ADR-001 establece NestJS para el backend.
