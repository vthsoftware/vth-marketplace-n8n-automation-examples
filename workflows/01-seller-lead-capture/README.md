# WF-01 — Seller Lead Capture

**Estado de diseño:** Alta prioridad para validación y adquisición de vendedores.  
**Complejidad estimada:** Media  
**Trigger:** `seller.lead.submitted` desde formulario controlado o backend.  
**Fuente de verdad:** CRM o lead store designado.

## Objetivo

Capturar interesados en vender, normalizar sus datos, evitar duplicados, asignar una calificación inicial explicable y registrar el lead para seguimiento.

## Flujo

1. Recibir y validar envelope.
2. Aplicar idempotencia por `event_id` y bifurcar explícitamente: evento nuevo continúa; duplicado responde sin repetir efectos.
3. Normalizar email y señales del formulario.
4. Calcular score inicial explicable.
5. Hacer upsert en CRM por API.
6. Enviar confirmación al interesado.
7. Registrar resultado y correlación.

## Qué puede hacer n8n

- Normalizar datos de bajo riesgo.
- Crear o actualizar un lead por API.
- Generar score inicial explicable.
- Enviar confirmación y avisos internos.

## Qué no debe hacer n8n

- Activar un vendedor en el core.
- Escribir directamente en tablas productivas.
- Usar datos sensibles sin finalidad.
- Enviar campañas sin base válida de comunicación.

## JSON importable

`workflow.example.json` contiene una reconstrucción pública del workflow con nodos core de n8n y adaptadores HTTP. Está inactivo por defecto y no incluye credenciales ni endpoints privados.

Antes de activar:

1. configurar variables de entorno o sustituir los adaptadores;
2. implementar autenticidad del webhook cuando aplique;
3. configurar persistencia durable de idempotencia y auditoría;
4. definir política de reintentos y cooldown;
5. probar duplicados, fallos parciales y errores transitorios.

## Payload de referencia

`../../contracts/examples/seller-lead-submitted.json`

## Criterios de observabilidad

- ejecución y versión del workflow;
- `event_id` y `correlation_id` cuando corresponda;
- resultado: success, partial, failed, duplicate o rejected;
- duración total;
- intentos y proveedor involucrado;
- logs sin secretos ni PII excesiva.
