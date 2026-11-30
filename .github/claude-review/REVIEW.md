# Criterios de revisión IA

> Ubicación en el repo: `.github/claude-review/REVIEW.md`
> El workflow lee este fichero de la **rama destino** de la PR. Para cambiar los criterios, hay que hacerlo con una PR propia hacia `develop` (y después a `main`).
> Propuesta inicial: ajustar con el equipo tras las primeras semanas de uso.

## 1. Principios

- Revisa solo lo que está en el diff de la PR.
- Reporta solo problemas reales y concretos, con su impacto. Las preferencias personales y las alternativas igual de válidas no son hallazgos.
- Estilo, formato, orden de `using`, nombres y espacios en blanco **no** se revisan: los cubren `.editorconfig` y los analizadores.
- Si un patrón está en esta lista y el código lo cumple, no lo menciones.

## 2. Severidades

| Severidad | Cuándo | Efecto |
|---|---|---|
| 🔴 BLOQUEANTE | Comportamiento incorrecto o pérdida/corrupción de datos; vulnerabilidad de seguridad; secreto o credencial en el código; bucle infinito o recursión de plugins; valor dependiente de entorno que romperá el despliegue en PRE/PRO; cambio incompatible en el contrato de una Custom API sin reflejarlo en la PR | Bloquea el merge |
| 🟠 IMPORTANTE | Rendimiento evitable con impacto real; control de errores ausente en un punto de fallo probable; lógica nueva de plugin o Custom API sin tests unitarios | Comentario en línea, no bloquea |
| 🟡 SUGERENCIA | Legibilidad o mantenibilidad con beneficio claro | Solo en el resumen, máximo 10 |

## 3. Plugins y Custom APIs (C#)

**🔴 Bloqueante**
- Campos de instancia mutables en la clase del plugin: los plugins deben ser stateless.
- GUIDs, URLs, nombres de entorno o IDs de usuario/equipo escritos en el código. Deben venir de variables de entorno de Dataverse o de configuración del paso.
- Secretos, tokens o connection strings en el código o en la configuración no segura del paso.
- Actualizar en un plugin la misma entidad/atributo que lo dispara sin control de `Depth` ni filtros que eviten la recursión.
- Excepciones de negocio que no se lanzan como `InvalidPluginExecutionException`, o `catch` que traga la excepción sin relanzarla en operaciones síncronas.
- Llamadas HTTP externas en plugins síncronos sin timeout explícito.
- Uso del servicio en contexto SYSTEM cuando la operación debería respetar los privilegios del usuario, sin justificación.
- Custom API sin validación de los parámetros de entrada obligatorios.

**🟠 Importante**
- `new ColumnSet(true)` o recuperación de columnas que no se usan.
- `RetrieveMultiple` sin paginación cuando el volumen puede superar 5.000 registros.
- Consultas dentro de bucles que se pueden resolver con una sola consulta.
- Lógica de negocio nueva o modificada sin tests en el proyecto de tests (MSTest + Moq).
- Ausencia de trazas con `ITracingService` en ramas de error.
- Uso de imágenes (pre/post) que no estén registradas en el paso.

## 4. PCF (TypeScript)

**🔴 Bloqueante**
- Claves, tokens o URLs de entorno en el código.
- Acceso a datos de Dataverse fuera de `context.webAPI` sin justificación.

**🟠 Importante**
- Listeners, timers o suscripciones que no se liberan en `destroy()`.
- `any` en interfaces públicas del componente.
- Llamadas a la API repetidas en `updateView` sin control de cambios.

## 5. Power Automate (definiciones de flujo en la solución)

**🔴 Bloqueante**
- Conexiones directas en lugar de *connection references*.
- URLs, IDs o correos dependientes de entorno escritos en el flujo en lugar de variables de entorno.
- Credenciales o secretos en acciones HTTP.

**🟠 Importante**
- Acciones críticas sin gestión de errores (patrón Try/Catch con *scopes* y *run after*).
- Bucles *Apply to each* sobre colecciones grandes sin paginación ni control de concurrencia cuando el orden importa.

## 6. Soluciones y configuración

**🔴 Bloqueante**
- Valores actuales de variables de entorno incluidos en la solución exportada (solo deben ir los valores por defecto).
- Componentes de otra solución o del sistema añadidos a la solución sin que formen parte del alcance de la PR.
- Eliminación de columnas, tablas o componentes sin indicarlo en la descripción de la PR.

**🟠 Importante**
- Pasos de plugin sin *filtering attributes* en mensajes `Update`.
- Pasos síncronos registrados donde un paso asíncrono sería suficiente.

## 7. Seguridad general

**🔴 Bloqueante**
- Cualquier credencial, clave, token o secreto en cualquier fichero.
- Datos personales reales (nombres, correos, teléfonos de clientes) en datos de prueba o ficheros de configuración.
