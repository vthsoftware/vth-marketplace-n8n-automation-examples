# 04 — Observabilidad y FinOps de automatización

## Qué debe observarse

Una automatización útil también debe ser operable. Como mínimo, cada ejecución importante debería poder responder:

- ¿qué workflow corrió?;
- ¿qué versión?;
- ¿qué evento lo inició?;
- ¿a qué tenant pertenecía?;
- ¿qué resultado tuvo?;
- ¿cuánto tardó?;
- ¿cuántos intentos hizo?;
- ¿qué proveedor falló?;
- ¿cómo se correlaciona con backend u otros sistemas?

## Campos mínimos de auditoría

| Dimensión | Campos |
|---|---|
| Identidad | `workflow_id`, `workflow_version`, `execution_id` |
| Evento | `event_id`, `event_type`, `schema_version` |
| Contexto | `correlation_id`, `tenant_id` cuando corresponda |
| Resultado | `success`, `partial`, `failed`, `duplicate`, `rejected` |
| Tiempo | `started_at`, `finished_at`, `duration_ms` |
| Reintentos | `attempt`, `max_attempts`, `next_retry_at` |
| Proveedor | servicio, operación y código seguro de respuesta |

## Qué no registrar

- contraseñas;
- secretos;
- tokens completos;
- API keys;
- datos completos de tarjetas;
- documentos completos;
- payloads con PII innecesaria.

## Métricas por workflow

| Métrica | Pregunta que responde |
|---|---|
| Ejecuciones | ¿El volumen crece de forma razonable? |
| Tasa de éxito | ¿El flujo es confiable? |
| Duplicados | ¿Los productores están reintentando más de lo esperado? |
| Reintentos | ¿Se pagan varias ejecuciones por fallos evitables? |
| Duración | ¿Hay nodos lentos o proveedores degradados? |
| Costo por ejecución | ¿Sigue siendo una buena decisión usar n8n? |
| Retención | ¿Se conservan datos más tiempo del necesario? |

## Regla FinOps

> No migrar un workflow a código propio por moda. Extraerlo cuando criticidad, volumen, costo, latencia, testabilidad o mantenibilidad demuestren que n8n dejó de ser la mejor herramienta.

El costo debe compararse con:

- horas manuales evitadas;
- errores reducidos;
- velocidad ganada;
- tiempo de desarrollo ahorrado;
- costo de proveedores externos;
- costo de mantener código dedicado.

## Retención de ejecuciones

No todas las ejecuciones necesitan la misma retención. Conviene clasificar por criticidad, necesidad de auditoría y privacidad. Una ejecución de reporting puede requerir menos historial que un evento operativo bajo investigación.

La política concreta debe definirse al implementar cada entorno.
