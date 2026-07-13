# 02 — Contratos de eventos

## Envelope mínimo

Los workflows no reciben objetos arbitrarios. Todos los eventos deben viajar dentro de un envelope estable:

```json
{
  "event_id": "evt_01H...",
  "event_type": "payment.approved",
  "occurred_at": "2026-07-12T18:30:00Z",
  "schema_version": "1.0",
  "source": "marketplace-backend",
  "tenant_id": "seller_123",
  "correlation_id": "corr_456",
  "data": {
    "resource_id": "pay_789"
  }
}
```

## Semántica de los campos

| Campo | Regla |
|---|---|
| `event_id` | Único y estable. Sirve para deduplicación. |
| `event_type` | Determina el routing funcional. |
| `occurred_at` | Conserva contexto temporal y ayuda a detectar eventos antiguos. |
| `schema_version` | Permite evolucionar contratos sin romper consumidores. |
| `source` | Identifica el sistema emisor. |
| `tenant_id` | Contexto del vendedor cuando corresponde; nunca reemplaza autorización. |
| `correlation_id` | Conecta logs y ejecuciones end-to-end. |
| `data` | Solo la información necesaria para el workflow. |

## Eventos de esta versión

| Evento | Significado | Emisor | Fuente de verdad |
|---|---|---|---|
| `seller.lead.submitted` | Interesado en vender. | Landing/formulario controlado | CRM o lead store designado |
| `seller.created` | Vendedor creado. | Backend | Backend |
| `seller.approved` | Vendedor activado. | Backend | Backend |
| `seller.onboarding.incomplete` | Onboarding pendiente. | Backend o scheduler autorizado | Backend |
| `order.created` | Pedido creado. | Backend | Backend |
| `payment.approved` | Pago confirmado por proveedor y validado por backend. | Backend | Backend + proveedor |
| `order.shipped` | Pedido despachado. | Backend/logística autorizada | Backend |
| `order.delivered` | Pedido entregado. | Backend/logística autorizada | Backend |
| `inventory.low` | Disponibilidad bajo umbral. | Backend | Backend |
| `support.ticket.created` | Consulta, reclamo o devolución registrada. | Backend/formulario controlado | Backend o ticketing |

## Patrón de entrada

```mermaid
flowchart TD
    A[Backend o sistema autorizado] --> B[Webhook protegido de n8n]
    B --> C[Validación de autenticidad y esquema]
    C --> D[Idempotency Guard]
    D --> E[Evaluar respuesta del guard]
    E --> F{¿Duplicado?}
    F -- Sí --> G[Responder sin repetir efectos]
    F -- No --> H[Procesar acción operativa]
    H --> I[Registrar resultado]
    I --> J[Responder / cerrar ejecución]
```

## Reglas de compatibilidad

- Rechazar `schema_version` no soportadas.
- No cambiar la semántica de un campo existente sin versión nueva.
- Agregar campos opcionales de forma retrocompatible cuando sea posible.
- Mantener payloads mínimos para reducir exposición y acoplamiento.
- Evitar copiar PII o documentos completos cuando basta con una referencia segura.

## Esquema y payloads

Consulta:

- `contracts/event-envelope.schema.json`
- `contracts/examples/`

Los payloads de ese directorio utilizan identificadores y datos de muestra sin información productiva.
