# 03 — Confiabilidad y seguridad

## Idempotencia antes del efecto

Un webhook puede llegar más de una vez. Un proveedor puede reintentar. Una red puede cortar la respuesta después de que la acción ya ocurrió.

Por eso, antes de enviar un mensaje, crear una actividad o abrir un ticket, el workflow debe saber si el mismo evento ya produjo ese efecto.

```text
Evento evt_123 recibido
        ↓
¿evt_123 ya procesado para este efecto?
        ├── Sí → responder como duplicado seguro
        └── No → reservar/registrar clave → ejecutar → guardar resultado
```

La persistencia exacta queda fuera del repositorio público. Puede ser una tabla durable, un store de automatización o un servicio equivalente. La condición es que sobreviva reinicios y permita auditoría. Los workflows JSON convierten la respuesta del guard en una decisión explícita: `process` o `duplicate`; un duplicado no llega a los nodos que producen efectos externos.

## Autenticidad de webhooks

Para eventos sensibles se recomiendan, según criticidad:

- secreto compartido o firma HMAC;
- timestamp incluido en la firma;
- ventana temporal para reducir replay;
- `event_id` único;
- comparación segura de firma;
- rotación de credenciales;
- secretos separados por ambiente.

No se debe confiar solo en una URL difícil de adivinar.

## Clasificación de fallos

| Tipo | Ejemplos | Respuesta |
|---|---|---|
| Validación | Campo obligatorio ausente, versión no soportada | Rechazar y no reintentar automáticamente |
| Autenticidad | Firma inválida, timestamp fuera de ventana | Rechazar; alertar ante repetición |
| Transitorio | Timeout, 429, 5xx, proveedor caído | Reintento con backoff y límite |
| Funcional | Recurso inexistente, falta de consentimiento | No reintentar ciegamente |
| Duplicado | `event_id` ya procesado | Responder sin repetir efectos |
| Parcial | CRM actualizado, notificación falló | Reintentar solo el efecto fallido |

## Reintentos

Buenas prácticas:

- reintentar únicamente errores transitorios;
- usar backoff progresivo;
- fijar un máximo de intentos;
- registrar intento actual y último error;
- no repetir operaciones que ya produjeron efecto;
- separar el estado del workflow del estado autoritativo del negocio.

## Replay controlado

El replay sirve para reprocesar una automatización fallida. No equivale a repetir ciegamente toda la cadena.

Antes de un replay:

1. verificar `event_id`, `correlation_id`, workflow y versión;
2. revisar si el efecto externo ya ocurrió;
3. identificar qué paso falló;
4. confirmar que no se trata de una operación financiera que deba resolver el backend;
5. documentar operador, motivo y resultado.

## Seguridad mínima de la instancia

- n8n protegido y no expuesto innecesariamente;
- credenciales fuera de workflows exportados y repositorios;
- secretos separados por ambiente;
- tokens de servicio con mínimo privilegio;
- sin acceso global directo a la base productiva;
- logs sin secretos, tokens, tarjetas ni PII excesiva;
- backups y restauración cuando la automatización sea operacionalmente crítica.

## Aislamiento multi-tenant

Un workflow que recibe `tenant_id` no puede confiar en ese valor por sí solo. La autorización debe residir en el sistema que expone la API o en un gateway controlado.

n8n puede transportar el contexto, pero no sustituye controles de propiedad, permisos o scopes.


## Continuidad de contexto entre nodos

Una llamada HTTP puede devolver un body distinto del item que recibió. Por eso, los workflows no dependen de que un adaptador repita el evento original. Cuando un paso posterior necesita datos anteriores, utiliza referencias explícitas a nodos previos o un nodo de restauración de contexto. Esta regla evita perder `event_id`, `correlation_id`, payload funcional o decisiones de routing después de CRM, ticketing, notificaciones, auditoría o gateways.
