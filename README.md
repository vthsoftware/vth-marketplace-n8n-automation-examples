# Marketplace n8n Automation Workflows

Repositorio público y sanitizado de **VTH SOFTWARE** con blueprints de automatización para una plataforma marketplace modular en evolución.

El contenido parte de una iniciativa estratégica real y conserva las decisiones técnicas que definen dónde conviene usar n8n, qué responsabilidades permanecen en backend y cómo deben tratarse eventos, idempotencia, reintentos, seguridad, observabilidad y costos. Se retiraron nombres internos, credenciales, URLs privadas, identificadores productivos, cifras privadas y configuraciones que no corresponde exponer públicamente.

## Principio rector

> **n8n orquesta procesos operativos e integraciones; el backend conserva la fuente de verdad del dinero, los pedidos, el inventario, la autorización y la consistencia transaccional.**

La pregunta que guía cada automatización es simple:

> **¿Puede este proceso fallar, repetirse o retrasarse sin comprometer dinero, inventario, autorización, consistencia del pedido o seguridad crítica?**

Cuando la respuesta es no, la responsabilidad permanece en el backend.

## Qué contiene este repositorio

Ocho workflows reconstruidos y sanitizados, diseñados para poder importarse en n8n y completarse con los adaptadores de cada entorno:

| ID | Workflow | Papel dentro de la plataforma |
|---|---|---|
| WF-01 | Seller Lead Capture | Captura, normalización, deduplicación y calificación inicial de vendedores interesados. |
| WF-02 | Seller Onboarding | Comunicaciones, tareas y recordatorios alrededor del alta de vendedores. |
| WF-03 | Order Lifecycle Notifications | Notificaciones derivadas de pedidos y pagos ya confirmados por el backend. |
| WF-04 | CRM Follow-up | Seguimiento comercial y actividades sin trasladar al CRM la autoridad del negocio. |
| WF-05 | Operational Alerts | Agrupación, cooldown, escalamiento y trazabilidad de alertas operativas. |
| WF-06 | Basic Reporting Digest | Resúmenes periódicos que combinan explícitamente métricas read-only de backend y CRM. |
| WF-07 | Low Stock Alerts | Avisos de stock bajo sin modificar inventario ni reservas. |
| WF-08 | Support Intake & Triage | Ingreso, clasificación inicial y escalamiento inmediato solo para severidades altas o críticas. |

## Estructura

```text
vth-marketplace-n8n-automation-examples/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── 01-automation-boundaries.md
│   ├── 02-event-contracts.md
│   ├── 03-reliability-and-security.md
│   ├── 04-observability-and-finops.md
│   ├── 05-reconstruction-and-import.md
│   └── 06-roadmap-and-workflow-priorities.md
├── diagrams/
│   ├── 01-automation-boundary.md
│   ├── 02-event-to-automation-flow.md
│   ├── 03-workflow-map.md
│   └── 04-failure-retry-replay.md
├── workflows/
│   ├── 01-seller-lead-capture/
│   ├── 02-seller-onboarding/
│   ├── 03-order-lifecycle-notifications/
│   ├── 04-crm-follow-up/
│   ├── 05-operational-alerts/
│   ├── 06-basic-reporting-digest/
│   ├── 07-low-stock-alerts/
│   └── 08-support-intake-triage/
├── contracts/
│   ├── event-envelope.schema.json
│   └── examples/
└── templates/
    ├── workflow-design-checklist.md
    ├── webhook-security-checklist.md
    ├── automation-readiness-scorecard.md
    └── replay-review-checklist.md
```

## Estado de los workflows

Los archivos `workflow.example.json` son **reconstrucciones públicas importables**. No contienen credenciales ni referencias productivas y permanecen inactivos por defecto. Después de importarlos se deben configurar los endpoints, secretos, credenciales, persistencia de idempotencia, canales de comunicación y políticas de reintento de cada entorno.

La intención no es aparentar un despliegue que todavía no existe. El repositorio documenta cómo se diseñaron estos workflows para una plataforma concreta y qué límites deben respetarse cuando se implementen.

## Variables de entorno usadas en los JSON

Los workflows utilizan expresiones con variables de entorno para no incrustar secretos ni URLs:

```text
AUTOMATION_GATEWAY_BASE_URL
AUTOMATION_SERVICE_TOKEN
CRM_API_BASE_URL
BACKEND_READ_API_BASE_URL
NOTIFICATION_API_BASE_URL
ALERTING_API_BASE_URL
TICKETING_API_BASE_URL
```

Cada instalación debe reemplazarlas por su configuración real o adaptar los nodos a su mecanismo de credenciales.

## Decisiones técnicas que se preservan

- API y eventos como contratos oficiales entre backend, n8n y sistemas externos.
- Idempotencia o deduplicación antes de ejecutar efectos externos, con bifurcación explícita para eventos nuevos y duplicados.
- Webhooks sensibles con autenticidad, protección contra replay y trazabilidad.
- Una fuente de verdad explícita por cada dato.
- Reintentos solo para fallos transitorios y con backoff limitado.
- Cooldown con rama de supresión explícita para evitar alertas repetidas.
- Replay controlado, nunca automático sobre operaciones financieras.
- n8n sin acceso directo global a tablas productivas.
- Logs sin secretos, tokens, tarjetas ni PII excesiva.
- Automatización medida por valor, costo, latencia, fallos y volumen.

## Diagramas

Los archivos dentro de `diagrams/` utilizan Mermaid. GitHub los renderiza directamente como diagramas dentro del Markdown.

## Licencia

CC BY-NC 4.0. Consulta `LICENSE` para las condiciones.

---

**VTH SOFTWARE** — Validamos antes de desarrollar.
