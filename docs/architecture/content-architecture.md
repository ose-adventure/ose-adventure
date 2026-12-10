# Arquitectura de contenido y aventuras

**Estado:** propuesta de detalle conforme a DA-005, DA-006 y DA-007. No define un esquema JSON final.

## Principios

- Aventura es contenido estructurado, validado y versionado, no flujo codificado en Angular.
- El contenido es separado del estado mutable de cada `GameSession`.
- Narrativa y mecánicas tienen campos y contratos distintos.
- Datos declarativos nunca ejecutan JavaScript/TypeScript arbitrario.
- La sesión conserva referencias inmutables de aventura, perfil y estrategias.
- El jugador recibe solo la proyección autorizada; secretos permanecen en servidor.

## Origen, repositorio y catálogo

DA-006 fija Git como origen oficial y MongoDB como catálogo de ejecución. La estructura de archivos propuesta es:

```text
libs/game-content/
  adventures/
    <adventure-id>/
      manifest.json
      versions/<version>/
        adventure.json
        assets-metadata.json
  rules-profiles/
    <profile-id>/<version>.json
```

La estructura exacta y el almacenamiento/servicio de assets requieren decisión. No incluir contenido con derechos inciertos ni secretos de usuario en Git. Las aventuras oficiales se revisan mediante PR. El importador coordinado por la capa de aplicación de `apps/api` lee las definiciones de `game-content`, valida con `adventure-engine` y publica una nueva versión en `adventures` y `adventure_versions`. `game-content` se mantiene centrado en datos y no depende directamente del motor; no hay ciclo entre contenido y validación.

## Modelo declarativo conceptual

Un paquete de aventura contiene identidad/versión, `schemaVersion`, metadatos permitidos, escena inicial, escenas, localizaciones y conexiones, decisiones, condiciones, efectos, disparadores, tablas/datos y referencias a extensiones registradas. El formato final no está aprobado.

Representación conceptual ilustrativa, no esquema definitivo:

```json
{
  "schemaVersion": "1",
  "adventureId": "original-demo",
  "version": "1.0.0",
  "startSceneId": "arrival",
  "scenes": [
    {
      "id": "arrival",
      "narrative": { "text": "Original narrative placeholder." },
      "choices": [
        {
          "id": "leave",
          "conditions": [],
          "effects": [],
          "targetSceneId": "road"
        }
      ]
    }
  ]
}
```

Los textos de ejemplo son marcadores originales. El JSON no debe contener código ni campos de cálculo autoritativo enviados al cliente.

## Validación de esquema y grafo

Antes de importar, validar:

1. Tamaño, profundidad, encoding, campos permitidos y `schemaVersion`.
2. Identidad, versión y coherencia de metadatos.
3. IDs únicos y todas las referencias a escenas, localizaciones, opciones, tablas y extensiones.
4. Condiciones, operandos y parámetros contra esquemas versionados.
5. Efectos válidos y compatibles con mutaciones permitidas del dominio.
6. Condiciones de acceso y targets de transiciones.
7. Nodos inalcanzables, destinos faltantes y dead ends, salvo finales intencionales.
8. Cualquier límite de evaluación para prevenir ciclos o explosión de carga.
9. Compatibilidad con estrategias de reglas admitidas.
10. Ausencia de código ejecutable y comprobaciones de contenido/secreto y licencia aplicables.

El validador debe reportar errores con ruta de campo y causa. Contenido inválido no se importa parcialmente.

## `schemaVersion` y publicación

`schemaVersion` identifica la estructura del documento; `version` identifica una edición de la aventura. No confundirlos con las versiones de reglas o extensiones.

Flujo propuesto:

1. Autor actualiza JSON en Git y fuentes/licencia.
2. Revisión humana comprueba narrativa, reglas referenciadas y derechos.
3. Validación automática de esquema, grafo y extensiones.
4. El importador de la capa de aplicación de `apps/api` usa `game-content` como fuente y `adventure-engine` para validar; después importa el paquete completo en Mongo de destino.
5. Importación idempotente crea la versión si no existe; no sobrescribe una versión publicada con contenido distinto.
6. Catálogo expone solo aventuras habilitadas.
7. Inicio de sesión fija IDs y versiones; una corrección publica nueva versión.

La importación automatizada, credenciales, firma de artefacto, transición de estado y autorización de publicación son detalles pendientes. No se añade una consola de administración al MVP por esta propuesta.

## Inmutabilidad y compatibilidad

Publicado significa inmutable: retirar una versión del catálogo nuevo no equivale a borrar la dependencia de sesiones existentes. `GameSession` conserva `adventureId`, `adventureVersion`, `schemaVersion`, identificador/versión del perfil y versiones de estrategias necesarias.

Las implementaciones históricas que una sesión activa necesita deben seguir disponibles o migrarse mediante una transición explícita aprobada y probada. Mantener el número de versión sin código capaz de resolverlo no garantiza compatibilidad.

Cambios incompatibles de estructura requieren nueva `schemaVersion` y estrategia de lectura/migración. Nunca migrar semántica narrativa o de reglas silenciosamente para una partida en curso.

## Extensiones TypeScript

DA-007 aprueba un registro modular, versionado y estático compilado con el backend. No es un sistema de plugins dinámicos.

Categorías previstas:

- **Universales:** comportamientos genéricos requeridos por el alcance, implementados con contrato estable.
- **Temáticas:** reutilizables entre aventuras si un caso del MVP lo justifica.
- **Específicas:** comportamiento necesario para una aventura oficial concreta.

La división es de organización de código, no de permisos ni de publicación de contenido comunitario. Extensiones deben registrarse con `id` y `version`; validar parámetros y compatibilidad contra esa entrada.

### Contratos conceptuales

| Contrato | Propósito | Restricción |
|---|---|---|
| `Condition` | Consulta si el contexto cumple un predicado | Solo lectura, determinista y sin I/O |
| `Action` | Resuelve un comando de jugador permitido | Valida estado y produce resultado explícito |
| `Effect` | Describe cambios permitidos al estado | Se valida y aplica en transición transaccional |
| `Trigger` | Decide si un evento/efecto se activa | Evaluación acotada y orden definido |

No se prescribe forma final de interfaces TypeScript. Las extensiones reciben contexto mínimo de solo lectura y servicios explícitos, no una conexión o contenedor Nest completo.

## Orden, ciclos y ejecución controlada

El motor define orden determinista de evaluación y efectos; contenido no selecciona orden arbitrario. Se limita número de pasos, profundidad y tamaño de datos. El comportamiento ante ciclos debe alinearse con el modelo de aventura y los finales legítimos: el validador detecta referencias y ciclos prohibidos, pero no se prohíben bucles de juego intencionales sin una regla aprobada.

Acciones consumen tiempo solo conforme a acciones de juego aceptadas; lectura, desconexión o tiempo real no avanzan el reloj (DF-006).

## Evolución futura

Un editor futuro, fuera del MVP, puede consumir el mismo contrato de validación e importación y producir los mismos paquetes declarativos. No se diseña ni implementa interfaz de autor, publicación privada/comunitaria, moderación, marketplace ni carga de plugins por esta arquitectura.

## Licencias

El contenido del catálogo oficial de MVP debe ser original o tener permiso y atribución revisados. La licencia de OSE y los derechos de redistribución de texto, tablas, monstruos, objetos, arte, aventuras y marcas permanecen pendientes. No asumir que una fuente pública puede republicarse. El validador no sustituye revisión legal.

## Trazabilidad

RF-ADV-01 a RF-ADV-05, RF-EXP-01 a RF-EXP-04 y RF-CNT-01/RF-CNT-02 quedan cubiertos por contenido validado, motor, registro e importación. DF-001, DF-002, DF-005, DF-006, DF-009, DF-010 y DF-012 limitan alcance y comportamiento.

## Referencias

- Normativa: [architecture-decisions.md](architecture-decisions.md), DA-005, DA-006 y DA-007.
- Requisitos: [../product/functional-requirements.md](../product/functional-requirements.md).
- Reglas de aventura: [../../.github/instructions/adventure-engine.instructions.md](../../.github/instructions/adventure-engine.instructions.md).
