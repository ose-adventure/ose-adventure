# Estrategia de pruebas

**Estado:** estrategia propuesta. El repositorio no tiene runner ni CI configurados; no se ha instalado o configurado ninguna herramienta.

## Objetivos y niveles

Verificar reglas y transiciones observables, aislamiento por usuario, persistencia transaccional, compatibilidad de versiones y recorrido completo del MVP sin servicios externos vivos en pruebas automatizadas.

| Nivel | Alcance |
|---|---|
| Unitario | Dominio, motores, esquemas, validadores, proyecciones y lógica de idempotencia |
| Integración | NestJS, guards, repositorios MongoDB, transacciones, importador y adaptador Firebase/emulador |
| Contrato | Compatibilidad entre DTO API, cliente Angular y respuestas del backend |
| E2E | Recorrido de registro, personaje, aventura, acción, guardado, recuperación y desenlace |
| Seguridad | IDOR, filtrado de secretos, inputs malformados, abuso de comandos y ausencia de confianza en cliente |

## Herramientas candidatas

- **Jest** para TypeScript unitario e integración, en línea con el stack previsto. Angular deberá seguir el runner compatible con la versión seleccionada/configurada al inicializar.
- **Playwright** para el recorrido web E2E y las verificaciones de accesibilidad automatizables, según la infraestructura aprobada.
- **MongoDB de pruebas compatible con replica set** para validar transacciones de DA-003. Puede ser un servicio aislado de CI o una solución efímera; la herramienta exacta y sus dependencias requieren decisión.
- **Firebase Emulator Suite** para pruebas aisladas de autenticación, si el comportamiento del SDK/configuración lo requiere; no usar servicios reales ni credenciales productivas.
- Un validador de JSON Schema (por ejemplo, una biblioteca compatible con el proyecto) para contenido. La biblioteca y versión no están aprobadas; no introducirla sin revisar la configuración existente.

Las versiones y elección definitiva se establecen al inspeccionar manifiestos y generadores Nx. No asumir que estas herramientas están instaladas.

## Pruebas unitarias

- Dominio: invariantes, transiciones permitidas y rechazo de estados inválidos.
- API/application: mapeo de identidad, autorización, conflictos, filtros y manejo explícito de errores.
- Presentación Angular: estados de carga, error y vacío, interacción accesible y consumo tipado de respuestas.
- Ninguna prueba debe comprobar detalles privados de implementación si puede verificar el resultado observable.

## Motor de reglas determinista

Inyectar una interfaz `DiceRoller` (nombre de referencia aprobado en DA-005) y reloj de juego. Pruebas usan implementaciones controladas/sembradas; no depender de `Math.random()` o reloj real. Cubrir límites, expresiones inválidas, resultados permitidos, comportamiento de cada estrategia y compatibilidad de versiones una vez que OSE Rules Specialist haya documentado la regla fuente.

No probar como regla oficial una variante pendiente (CA ascendente/descendente, iniciativa, carga o muerte) hasta su aprobación.

## Motor de aventuras y contenido

Por cada versión JSON, validar:

- schemaVersion conocido, campos requeridos y límites;
- referencias a escenas/localizaciones/choices existentes;
- destinos inválidos, nodos inalcanzables y dead ends no intencionales;
- condiciones y operandos conocidos;
- extensiones registradas con versión compatible y parámetros válidos;
- orden determinista de condiciones y efectos;
- ciclos y límites de evaluación según reglas de contenido aprobadas;
- ausencia de código ejecutable y secretos expuestos en la proyección.

Pruebas unitarias cubren condiciones true/false, acciones disponibles/no disponibles, efectos aplicados o rechazados sin cambio parcial, disparadores, transiciones, escenas terminales y datos malformados. Las decisiones sobre ciclos permitidos deben ajustarse a las instrucciones del motor de aventuras.

## Integración: concurrencia, idempotencia y atomicidad

Ejecutar sobre MongoDB con transacciones habilitadas. Casos mínimos:

1. Ejecución exitosa: sesión, eventos y recibo se confirman juntos y quedan asociados a la revisión original.
2. Duplicado secuencial con mismo `actionId` y payload: recupera el resultado original; no aumenta revisión, eventos, tiradas, recompensas, daño ni cambios de estado.
3. Mismo `actionId` con payload/fingerprint distinto: conflicto y ninguna mutación.
4. Duplicados concurrentes con el mismo identificador: una sola ejecución resuelve y confirma; no se generan tiradas duplicadas y las demás peticiones esperan/recuperan el resultado o reciben un error reintentable explícito.
5. Dos acciones nuevas distintas con la misma revisión: solo una confirma; la otra recibe conflicto sin pisar estado.
6. Fallo entre escritura de sesión, eventos y recibo: la transacción revierte todo; no queda resultado parcialmente aceptado.
7. Pérdida de respuesta posterior al commit: reenvío del mismo ID recupera el recibo sin volver a tirar dados ni aplicar efectos.
8. Resultado de commit incierto: reintentar commit según el driver y consultar la fuente autoritativa; el comportamiento no duplica ejecución y conserva el mismo ID hasta resolver.
9. Replay cuya revisión original es menor que la sesión vigente: devuelve la respuesta original después de autorización, sin tratarlo como un conflicto de revisión de una acción nueva.
10. Recuperación de recibo no autorizado: usuario distinto/no autorizado no recibe resultado, existencia ni contenido asociado al recibo.
11. Respuestas retrasadas o fuera de orden: el frontend nunca reduce la revisión visible ni añade eventos antiguos al diario; descarta la respuesta antigua y obtiene el estado visible vigente por GET cuando sea necesario.
12. Prevención observable de efectos dobles: comprobar que retries/duplicados no vuelven a causar daño, conceder recompensas ni aplicar otras mutaciones.
13. Reintento de callback transaccional conserva el resultado aleatorio de la misma invocación.
14. Recuperación tras cerrar/abrir carga exactamente la última revisión confirmada.
15. Paginación por cursor: empates en `createdAt` no omiten/duplican registros gracias al tie-breaker; cambios en `updatedAt` no desplazan resultados entre páginas.

La reserva exclusiva usada para evitar que duplicados concurrentes resuelvan dados más de una vez es una propuesta de implementación; las pruebas verifican el comportamiento, no una estrategia interna concreta. Estas pruebas son críticas para RF-SES-02 y RF-SES-03 y RT-06.

## Pruebas de autenticación y seguridad

- Token ausente, malformado, expirado, audiencia/emisor incorrecto.
- Rechazo de tokens con firma, issuer, audience o expiración inválidos.
- Identidad externa única por issuer-subject, alta idempotente de perfil y carrera de primer acceso.
- No vinculación automática de usuarios con el mismo email y separación del `UserId` interno.
- Usuario A no consulta ni muta recursos de B, incluidos eventos.
- Usuario A no recupera un recibo de una sesión de B; la autorización ocurre antes de exponer resultado o existencia.
- Cliente no puede elegir resultado de dado, daño, propietario o secreto.
- Respuestas/errores no exponen escenas no descubiertas.
- Comando inválido, acción no disponible, payload excesivo, extensión desconocida y contenido con código ejecutable son rechazados.
- No se registran tokens o payloads privados completos.

## Pruebas de contrato y E2E

Contratos verifican discriminadores de acción, errores, revisión, idempotencia y campos visibles. El E2E prioritario recorre el criterio integral en [functional-requirements.md](../product/functional-requirements.md): autenticarse, crear/seleccionar personaje, iniciar la aventura demo, explorar, resolver escena y encuentro, cerrar, reanudar y llegar al desenlace; una segunda identidad no accede a la partida.

El contenido demo es original o autorizado. Las pruebas no deben incorporar textos, tablas o arte protegidos sin permiso confirmado.

## Compatibilidad de versiones

- Cada fixture/version publicada debe seguir validándose tras cambios.
- Una partida iniciada continúa usando versiones fijadas de aventura, perfil y estrategias.
- Cambios de schema requieren pruebas de migración o lectura compatible antes de desplegar.
- Rechazar versión incompatible con error explícito; no sustituir silenciosamente reglas históricas por la actual.
- Retirar versiones solo cuando ninguna sesión soportada las necesite y exista decisión de ciclo de vida.

## CI propuesto

Una futura pipeline debería ejecutar, en orden de costo: formato/lint y límites Nx; typecheck/build afectado; pruebas unitarias; validación de contenido; integración de MongoDB transaccional y autenticación aislada; contratos; E2E priorizado. La configuración de workflow y herramientas de CI/CD no está aprobada ni se modifica en este encargo.

## Responsabilidades del agente QA

- Convertir RF y criterios aprobados en pruebas observables y deterministas.
- Revisar caminos normales, límites, input inválido, autorización y fallos de persistencia.
- Validar fixtures de aventura y aislamiento entre usuarios.
- Informar comandos exactos, resultados y cobertura no ejecutada.
- No relajar aserciones, deshabilitar seguridad o presentar como cubiertas reglas pendientes.

## Trazabilidad

RF-RUL-01 a RF-RUL-06: determinismo y estrategia. RF-ADV-01 a RF-ADV-05: validación, evaluación y extensiones. RF-SES-01 a RF-SES-04: persistencia, recuperación y diario. RF-USR-01/RF-USR-02 y RF-CHR-01 a RF-CHR-04: autorización y comportamiento de recursos. RT-01 a RT-07 son requisitos transversales propuestos en el documento funcional.

## Referencias

- [architecture-decisions.md](architecture-decisions.md), DA-003, DA-005, DA-006 y DA-007.
- [../product/mvp-scope.md](../product/mvp-scope.md).
- [../../.github/instructions/testing.instructions.md](../../.github/instructions/testing.instructions.md).
