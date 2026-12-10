# Seguridad y privacidad

**Estado:** diseño de seguridad propuesto conforme a DA-002 y a las instrucciones del repositorio. Requiere revisión de implementación y de privacidad antes de producción.

## Límites de confianza

Se consideran no confiables: navegador, cuerpos y cabeceras HTTP, IDs proporcionados por el cliente, contenido importado, estado recuperado del cliente y cualquier dato persistido sin validar. El backend es autoridad de identidad, propiedad, reglas, azar, transiciones, secretos y estado persistido.

```mermaid
flowchart LR
  Browser[Browser no confiable] -->|ID token + JSON| API[API NestJS]
  Browser -->|Firebase Client SDK| Firebase[Firebase Authentication]
  Firebase -->|Firebase ID token| Browser
  Google[Google: proveedor de Firebase] --> Firebase
  API -->|verifica Firebase ID token| Admin[Firebase Admin SDK / adaptador]
  Admin -->|claims verificados| API
  API -->|consultas autorizadas| DB[(MongoDB)]
  API -->|contexto limitado| Ext[Extensiones compiladas y revisadas]
  Content[JSON de Git] -->|validación estricta| Publisher[Validador/importador]
  Publisher --> DB
```

## Firebase Authentication y Google

1. Angular usa Firebase Client SDK para autenticarse con Firebase Authentication; Google es un proveedor de Firebase, no un emisor de token consumido directamente por la API.
2. El cliente obtiene un Firebase ID token y lo presenta como bearer token. No se guarda secreto administrativo en el bundle.
3. NestJS verifica el token con Firebase Admin SDK desde un adaptador de infraestructura y configuración del proyecto/entorno confiable. Debe validar firma, issuer, audience y expiración; nunca basta con decodificar el JWT.
4. El backend usa el `issuer` y `subject` verificados del Firebase ID token como identidad externa. La combinación issuer-subject identifica de forma única la identidad; Google no sustituye al issuer Firebase.
5. El `UserId` interno permanece independiente de Firebase y Google. El email puede conservarse como dato de perfil, pero no es un identificador inmutable; no se enlazan cuentas automáticamente solo porque compartan email.
6. Si no existe perfil, crear `User` de forma atómica/idempotente sobre la identidad única issuer-subject. Una carrera de dos primeros accesos debe converger al mismo perfil, no duplicarlo.
7. Los roles y permisos de aplicación permanecen bajo control del backend; no se aceptan como autoridad roles aportados por el cliente.
8. La autorización se basa en identidad interna verificada y propiedad comprobada en cada operación.

DA-002 no aprueba que Google sea el único proveedor, ni el plan Spark. Revisar cuotas, condiciones comerciales, estrategia de cuentas y opciones futuras antes de producción.

## Identidad, autorización y acceso a sesiones

- Toda consulta por `sessionId`, `characterId`, aventura privada futura o diario debe ser autorizada en servidor.
- Construir filtros Mongo con `ownerId` del principal autenticado, no con `ownerId` del body.
- Validar que el `characterId` de inicio pertenece al usuario y que la versión de aventura es elegible.
- Revalidar autorización dentro del caso de uso de comandos; no confiar en IDs ocultos por Angular.
- Verificar autorización y propiedad de la sesión antes de consultar o devolver un `action_receipt`; un recibo no es una ruta alternativa de acceso al estado.
- El resultado recuperado es una proyección visible de la acción original. No devolver estado interno, secretos, eventos no autorizados ni campos de fingerprint que revelen datos sensibles.
- No filtrar existencia de recursos ajenos mediante diferencias de detalle, logs o errores innecesarios.
- Las acciones disponibles enviadas a cliente son indicativas; el backend vuelve a comprobar estado y reglas.
- No conceder acceso de moderador/admin por claims no verificados o campos editables del usuario.

## Tokens, secretos y transporte

- Firebase Admin credentials, claves, MongoDB URI y secretos de despliegue se gestionan fuera del repositorio y del frontend.
- Preferir identidad de workload/credenciales administradas en despliegue cuando estén disponibles; no incorporar claves de servicio a Git.
- Usar TLS en producción y proteger variables/secretos por entorno y mínimo privilegio.
- CORS limitado a orígenes aprobados. Como propuesta de transporte, usar bearer tokens Firebase en headers; si se opta por cookies, diseñar explícitamente CSRF, `SameSite`, `Secure` y expiración.
- No registrar tokens, payloads completos privados, secretos narrativos ni credenciales. Correlacionar con request ID y datos mínimos.
- Rotar y revocar credenciales, definir acceso de desarrolladores y separar proyectos Firebase/Mongo de desarrollo, pruebas y producción.

## Validación, abuso y secretos narrativos

- Validar todos los inputs HTTP y contenido JSON en runtime, con límites de tamaño, profundidad, longitud y número de elementos.
- Rechazar tipos de acción, condiciones, extensiones y referencias desconocidas.
- No construir queries Mongo mediante objetos arbitrarios del cliente; mapear campos permitidos.
- Escapar/sanitizar salida narrativa según contexto Angular para evitar XSS; no renderizar HTML arbitrario de aventuras.
- Aplicar límites de frecuencia y tamaño según riesgo en endpoints públicos; configurar rate limiting solo con parámetros revisados, sin debilitar autenticación.
- Construir vistas visibles en backend. Excluir secretos de escenas no descubiertas, condiciones ocultas, encuentros futuros y payloads internos, también en errores y diario.
- Considerar enumeración de IDs, fuerza bruta al login, denegación de servicio por JSON complejo, abuso de acciones repetidas y costos de Firebase.

## Extensiones TypeScript y contenido

- El registro de extensiones estático y compilado, de código confiable y revisado. TypeScript no es un sandbox.
- Prohibido cargar, evaluar o compilar código entregado en contenido/usuario en runtime.
- Extensiones no acceden directamente a MongoDB, red, filesystem, credenciales o proceso; reciben contexto mínimo y devuelven un resultado validable.
- Validar inputs, efectos y resultado; imponer límites de recursión y cantidad de efectos.
- La importación de Git valida schema, referencias, transiciones, versiones de extensión y tamaño. El contenido publicado es inmutable.
- Revisar dependencias y procedencia de código, cambios de extensiones y paquetes con evaluación humana.

## Amenazas y mitigaciones principales

| Amenaza | Mitigación propuesta |
|---|---|
| IDOR sobre sesiones/personajes | Autorización server-side en cada lectura/escritura y filtros por propietario |
| Manipulación de resultados | Resolver azar, reglas, daño y progresión en backend |
| Repetición de comando | Recibo único por `sessionId + actionId`; estado, eventos y recibo confirmados en transacción con revisión CAS |
| Duplicación de perfil o vinculación incorrecta | Índice único issuer-subject y alta idempotente; no enlazar solo por email |
| Recuperación no autorizada de acción | Autenticar y comprobar propiedad antes de consultar recibos; devolver solo resultado visible |
| Exposición de secretos | Proyección visible en servidor, errores genéricos y pruebas de no filtrado |
| Inyección NoSQL | DTO estrechos, mapping explícito y no pasar objetos cliente a queries |
| XSS narrativo | Render seguro, contenido textual/estructurado y no permitir HTML arbitrario |
| Ejecución arbitraria de contenido | JSON declarativo + registro estático de extensiones confiables |
| Abuso/DoS | Límites de payload, profundidad, frecuencia y trabajo de validación |
| Robo de secretos | Secret manager/identidad de workload, scopes mínimos, rotación y ausencia de frontend |
| Pérdida o corrupción de partida | Transacción estado-eventos, CAS, backup y pruebas de recuperación |

## Privacidad y RGPD

Antes de ofrecer el servicio públicamente, el responsable debe revisar base jurídica, transparencia, minimización, plazo de conservación, derechos de acceso/rectificación/supresión, eliminación de cuenta y recursos asociados, encargados de tratamiento, transferencias internacionales y mecanismos de ejercicio. La configuración Firebase/Mongo debe evaluarse para la región y el flujo real. Este documento no es asesoramiento legal ni declara conformidad RGPD.

No almacenar datos personales innecesarios ni datos de autenticación de Google. Definir qué ocurre con diarios, eventos y partidas al borrar un perfil; los requisitos concretos de retención y borrado son pendientes.

## Desarrollo y producción

- Usar proyectos, bases, cuentas y datos separados; pruebas nunca usan datos o credenciales de producción.
- Preferir emulador Firebase y MongoDB aislado/replica set de pruebas donde sea viable.
- Aplicar mínimo privilegio a las cuentas de base de datos.
- No habilitar reglas permisivas, CORS abierto o desactivación de guards para facilitar pruebas.
- Revisión humana de cambios en autenticación, permisos, secretos, transacciones y publicación de contenido.
- Registrar fallos de auth/autorización sin revelar si una cuenta externa existe.

## Pendientes de aprobación

Proveedor adicional, exclusividad de Google, plan Firebase, política de cuenta y borrado, región y retención de datos, límites de abuso, cookies vs bearer si cambia el cliente, requisitos legales y derechos de contenido. Ninguno se resuelve unilateralmente.

## Referencias

- Normativa: [architecture-decisions.md](architecture-decisions.md), DA-002, DA-003, DA-006 y DA-007.
- DF: DF-002, DF-004, DF-010 y DF-012.
- RF: RF-USR-01, RF-SES-01 a RF-SES-04 y RT-01 a RT-07.
- Instrucciones: [../../.github/instructions/security.instructions.md](../../.github/instructions/security.instructions.md).
