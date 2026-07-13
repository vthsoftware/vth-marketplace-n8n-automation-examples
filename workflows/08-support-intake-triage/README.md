# WF-08 — Support Intake & Triage

**Estado de diseño:** Media; necesaria antes de escalar volumen de soporte.  
**Complejidad estimada:** Alta  
**Trigger:** `support.ticket.created` desde backend o canal controlado.  
**Fuente de verdad:** Sistema de soporte para el ticket; backend para pedido, pago y devolución.

## Objetivo

Recibir consultas y reclamos, validar datos mínimos, clasificar, crear ticket y escalar sin resolver automáticamente decisiones sensibles.

## Flujo

1. Recibir ticket creado.
2. Validar actor, categoría y severidad.
3. Clasificar routing inicial y severidad.
4. Crear o actualizar ticket.
5. Escalar inmediatamente solo severidades `high` o `critical`.
6. Enviar acuse de recibo.
7. Auditar.

## Qué puede hacer n8n

- Clasificar inicialmente.
- Crear ticket.
- Asignar responsable.
- Enviar acuse y alertas proporcionales a la severidad.

## Qué no debe hacer n8n

- Aprobar devoluciones de dinero.
- Modificar pago o pedido.
- Aplicar sanción definitiva a vendedores.
- Exponer evidencias sensibles fuera del sistema autorizado.

## JSON importable

`workflow.example.json` contiene una reconstrucción pública del workflow con nodos core de n8n y adaptadores HTTP. Está inactivo por defecto y no incluye credenciales ni endpoints privados.

Antes de activar:

1. configurar variables de entorno o sustituir los adaptadores;
2. implementar autenticidad del webhook cuando aplique;
3. configurar persistencia durable de idempotencia y auditoría;
4. definir política de reintentos y cooldown;
5. probar duplicados, fallos parciales y errores transitorios.

## Payload de referencia

`../../contracts/examples/support-ticket-created.json`

## Criterios de observabilidad

- ejecución y versión del workflow;
- `event_id` y `correlation_id` cuando corresponda;
- resultado: success, partial, failed, duplicate o rejected;
- duración total;
- intentos y proveedor involucrado;
- logs sin secretos ni PII excesiva.
