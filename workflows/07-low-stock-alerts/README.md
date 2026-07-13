# WF-07 — Low Stock Alerts

**Estado de diseño:** Media; después de validar catálogo e inventario real.  
**Complejidad estimada:** Media  
**Trigger:** `inventory.low` emitido por backend.  
**Fuente de verdad:** Backend de inventario.

## Objetivo

Avisar disponibilidad baja manteniendo toda modificación, reserva y consistencia del inventario en el core.

## Flujo

1. Recibir evento del backend.
2. Validar que `available < threshold`.
3. Aplicar idempotencia y cooldown por vendedor/producto/variante/ubicación, con supresión explícita cuando ya existe una ventana activa.
4. Notificar al vendedor.
5. Auditar entrega.

## Qué puede hacer n8n

- Avisar.
- Agrupar alertas.
- Aplicar cooldown.
- Registrar entrega.

## Qué no debe hacer n8n

- Ajustar stock.
- Reservar unidades.
- Liberar reservas.
- Resolver concurrencia.

## JSON importable

`workflow.example.json` contiene una reconstrucción pública del workflow con nodos core de n8n y adaptadores HTTP. Está inactivo por defecto y no incluye credenciales ni endpoints privados.

Antes de activar:

1. configurar variables de entorno o sustituir los adaptadores;
2. implementar autenticidad del webhook cuando aplique;
3. configurar persistencia durable de idempotencia y auditoría;
4. definir política de reintentos y cooldown;
5. probar duplicados, fallos parciales y errores transitorios.

## Payload de referencia

`../../contracts/examples/inventory-low.json`

## Criterios de observabilidad

- ejecución y versión del workflow;
- `event_id` y `correlation_id` cuando corresponda;
- resultado: success, partial, failed, duplicate o rejected;
- duración total;
- intentos y proveedor involucrado;
- logs sin secretos ni PII excesiva.
