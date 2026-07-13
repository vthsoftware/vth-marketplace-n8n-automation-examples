# WF-03 — Order Lifecycle Notifications

**Estado de diseño:** Se activa después de tener pedidos y pagos autoritativos.  
**Complejidad estimada:** Alta  
**Trigger:** `order.created`, `payment.approved`, `order.shipped`, `order.delivered`.  
**Fuente de verdad:** Backend de pedidos y pagos; proveedor externo para la confirmación originaria del pago.

## Objetivo

Enviar comunicaciones a comprador, vendedor y operación a partir de estados ya confirmados, sin convertir n8n en fuente de verdad del pedido o del dinero.

## Flujo

1. Recibir evento confirmado.
2. Validar contrato e idempotencia; un evento duplicado no vuelve a despachar comunicaciones.
3. Construir contexto de notificación.
4. Despachar por adaptador autorizado.
5. Registrar resultado.

## Qué puede hacer n8n

- Enviar comunicaciones derivadas de eventos confirmados.
- Avisar al vendedor de un pedido pagado.
- Registrar entrega del mensaje.

## Qué no debe hacer n8n

- Aprobar un pago.
- Modificar importe o comisión.
- Cambiar el estado autoritativo del pedido.
- Crear liquidaciones o devoluciones.

## JSON importable

`workflow.example.json` contiene una reconstrucción pública del workflow con nodos core de n8n y adaptadores HTTP. Está inactivo por defecto y no incluye credenciales ni endpoints privados.

Antes de activar:

1. configurar variables de entorno o sustituir los adaptadores;
2. implementar autenticidad del webhook cuando aplique;
3. configurar persistencia durable de idempotencia y auditoría;
4. definir política de reintentos y cooldown;
5. probar duplicados, fallos parciales y errores transitorios.

## Payload de referencia

`../../contracts/examples/payment-approved.json`

## Criterios de observabilidad

- ejecución y versión del workflow;
- `event_id` y `correlation_id` cuando corresponda;
- resultado: success, partial, failed, duplicate o rejected;
- duración total;
- intentos y proveedor involucrado;
- logs sin secretos ni PII excesiva.
