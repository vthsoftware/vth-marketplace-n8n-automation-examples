# WF-04 — CRM Follow-up

**Estado de diseño:** Alta prioridad durante validación comercial.  
**Complejidad estimada:** Media  
**Trigger:** Schedule periódico sobre actividades vencidas.  
**Fuente de verdad:** CRM para seguimiento comercial; backend para entidades y estados del negocio.

## Objetivo

Detectar acciones comerciales pendientes, crear actividades y avisar prioridades sin duplicar la autoridad del backend.

## Flujo

1. Ejecutar schedule.
2. Consultar follow-ups por API.
3. Seleccionar acciones vencidas.
4. Crear actividad idempotente.
5. Evaluar prioridad y notificar únicamente follow-ups `high` o `critical`.

## Qué puede hacer n8n

- Consultar y actualizar seguimiento comercial.
- Segmentar por etapa.
- Crear actividades.
- Producir avisos internos.

## Qué no debe hacer n8n

- Sustituir al backend.
- Guardar credenciales o datos financieros.
- Autorizar descuentos o comisiones.
- Convertir el CRM en una fuente paralela de pedidos o pagos.

## JSON importable

`workflow.example.json` contiene una reconstrucción pública del workflow con nodos core de n8n y adaptadores HTTP. Está inactivo por defecto y no incluye credenciales ni endpoints privados.

Antes de activar:

1. configurar variables de entorno o sustituir los adaptadores;
2. confirmar que `/activities/upsert` sea idempotente para una misma acción vencida;
3. definir la frecuencia del schedule y la zona horaria del entorno;
4. validar que solo prioridades `high` o `critical` generen alerta adicional;
5. probar reejecuciones del schedule, fallos parciales y errores transitorios.

## Payload de referencia

`../../contracts/examples/crm-follow-up.json`

## Criterios de observabilidad

- ejecución y versión del workflow;
- `event_id` y `correlation_id` cuando corresponda;
- resultado: success, partial, failed, duplicate o rejected;
- duración total;
- intentos y proveedor involucrado;
- logs sin secretos ni PII excesiva.
