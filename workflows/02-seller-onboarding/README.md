# WF-02 — Seller Onboarding

**Estado de diseño:** Alta prioridad cuando exista backend real de vendedores.  
**Complejidad estimada:** Media/alta  
**Trigger:** `seller.created`, `seller.approved` y `seller.onboarding.incomplete`.  
**Fuente de verdad:** Backend de vendedores.

## Objetivo

Coordinar comunicaciones, tareas y recordatorios alrededor del alta sin asumir autoridad sobre estado, verificación, permisos o activación.

## Flujo

1. Recibir evento autoritativo del backend.
2. Validar envelope e idempotencia; un duplicado se cierra antes de crear actividades o enviar mensajes.
3. Mapear evento a acción de onboarding.
4. Crear o actualizar actividad operacional.
5. Enviar comunicación correspondiente.
6. Auditar ejecución.

## Qué puede hacer n8n

- Enviar mensajes de onboarding.
- Crear tareas y recordatorios.
- Consultar estado mediante API autorizada.
- Escalar excepciones.

## Qué no debe hacer n8n

- Aprobar o bloquear vendedores.
- Modificar roles o permisos críticos.
- Acceder indiscriminadamente a documentos sensibles.
- Cambiar datos financieros.

## JSON importable

`workflow.example.json` contiene una reconstrucción pública del workflow con nodos core de n8n y adaptadores HTTP. Está inactivo por defecto y no incluye credenciales ni endpoints privados.

Antes de activar:

1. configurar variables de entorno o sustituir los adaptadores;
2. implementar autenticidad del webhook cuando aplique;
3. configurar persistencia durable de idempotencia y auditoría;
4. definir política de reintentos y cooldown;
5. probar duplicados, fallos parciales y errores transitorios.

## Payload de referencia

`../../contracts/examples/seller-created.json`

## Criterios de observabilidad

- ejecución y versión del workflow;
- `event_id` y `correlation_id` cuando corresponda;
- resultado: success, partial, failed, duplicate o rejected;
- duración total;
- intentos y proveedor involucrado;
- logs sin secretos ni PII excesiva.
