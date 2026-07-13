# WF-06 — Basic Reporting Digest

**Estado de diseño:** Media; útil desde validación y primeros pilotos.  
**Complejidad estimada:** Media  
**Trigger:** Schedule diario o semanal.  
**Fuente de verdad:** APIs autorizadas de backend, CRM y analítica.

## Objetivo

Generar resúmenes periódicos de operación consumiendo APIs read-only y evitando una plataforma analítica sobredimensionada.

## Flujo

1. Ejecutar schedule.
2. Consultar en paralelo métricas read-only de backend y CRM.
3. Etiquetar cada fuente, combinarlas de forma explícita y formatear el digest.
4. Enviar digest.
5. Observar fallos y duración.

## Qué puede hacer n8n

- Consultar APIs.
- Agregar métricas simples.
- Formatear reportes.
- Enviar resúmenes.

## Qué no debe hacer n8n

- Calcular liquidaciones autoritativas.
- Acceder indiscriminadamente a la DB productiva.
- Reemplazar analítica especializada cuando la escala lo exija.
- Exponer cifras privadas públicamente.

## JSON importable

`workflow.example.json` contiene una reconstrucción pública del workflow con nodos core de n8n y adaptadores HTTP. Está inactivo por defecto y no incluye credenciales ni endpoints privados.

Antes de activar:

1. configurar variables de entorno o sustituir los adaptadores;
2. validar permisos de solo lectura para backend y CRM;
3. confirmar que ambas fuentes devuelvan una respuesta estable;
4. definir política de reintentos y alertas ante fallos parciales;
5. probar la ejecución con una fuente disponible y la otra degradada antes de decidir la política de producción.

## Payload de referencia

`../../contracts/examples/reporting-digest-request.json`

## Criterios de observabilidad

- ejecución y versión del workflow;
- `event_id` y `correlation_id` cuando corresponda;
- resultado: success, partial, failed, duplicate o rejected;
- duración total;
- intentos y proveedor involucrado;
- logs sin secretos ni PII excesiva.
