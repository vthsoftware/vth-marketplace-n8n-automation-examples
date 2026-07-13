# WF-05 — Operational Alerts

**Estado de diseño:** Media/alta cuando el volumen justifique alertas estructuradas.  
**Complejidad estimada:** Media  
**Trigger:** Eventos de error, fallos de integración, SLA o scheduler de controles.  
**Fuente de verdad:** Sistema que origina la condición; n8n centraliza aviso y seguimiento.

## Objetivo

Agrupar fallos, aplicar cooldown y comunicar condiciones operativas sin ejecutar correcciones críticas fuera del core.

## Flujo

1. Recibir condición operativa.
2. Validar y normalizar severidad.
3. Aplicar idempotencia y cooldown con ramas explícitas para duplicado, notificación habilitada o supresión.
4. Crear alerta operativa cuando el cooldown lo permite; si no, registrar la supresión.
5. Registrar resultado.

## Qué puede hacer n8n

- Agrupar fallos.
- Enviar alertas.
- Crear tickets.
- Mantener contexto de seguimiento.

## Qué no debe hacer n8n

- Reparar pagos, stock o permisos críticos.
- Cambiar estados del core.
- Exponer secretos en mensajes.
- Silenciar incidentes críticos sin política.

## JSON importable

`workflow.example.json` contiene una reconstrucción pública del workflow con nodos core de n8n y adaptadores HTTP. Está inactivo por defecto y no incluye credenciales ni endpoints privados.

Antes de activar:

1. configurar variables de entorno o sustituir los adaptadores;
2. implementar autenticidad del webhook cuando aplique;
3. configurar persistencia durable de idempotencia y auditoría;
4. definir política de reintentos y cooldown;
5. probar duplicados, fallos parciales y errores transitorios.

## Payload de referencia

`../../contracts/examples/integration-failed.json`

## Criterios de observabilidad

- ejecución y versión del workflow;
- `event_id` y `correlation_id` cuando corresponda;
- resultado: success, partial, failed, duplicate o rejected;
- duración total;
- intentos y proveedor involucrado;
- logs sin secretos ni PII excesiva.
