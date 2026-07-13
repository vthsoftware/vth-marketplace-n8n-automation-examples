# 01 — Límites de automatización

## Por qué existe esta frontera

La plataforma combina vendedores, compradores, catálogo, inventario, pedidos, pagos, soporte e integraciones. No todos esos procesos toleran el mismo nivel de retraso, repetición o fallo. Por eso la arquitectura separa con claridad el **core transaccional** de la **orquestación operativa**.

n8n se usa donde aporta velocidad de cambio, integración y ahorro de trabajo manual. El backend permanece como autoridad cuando una decisión afecta dinero, inventario, autorización, consistencia del pedido o seguridad crítica.

## Responsabilidades del backend

| Área | Responsabilidad autoritativa |
|---|---|
| Pagos | Validar la confirmación del proveedor, idempotencia financiera, estado del pago, devoluciones y conciliación crítica. |
| Pedidos | Crear y mantener el estado real del pedido y de los subpedidos. |
| Inventario | Reservas, disponibilidad, movimientos, concurrencia y fuente única de verdad. |
| Autorización | Identidad, roles, permisos, aislamiento multi-tenant y controles administrativos. |
| Comisiones y ledger | Cálculo financiero sensible y trazabilidad. |
| Reglas de negocio | Políticas e invariantes del dominio. |

## Responsabilidades adecuadas para n8n

| Capacidad | Uso |
|---|---|
| Onboarding | Emails, tareas, recordatorios, avisos internos y seguimiento. |
| CRM | Upsert de leads, etapas comerciales, actividades y recordatorios. |
| Notificaciones | Mensajes derivados de eventos ya confirmados por el backend. |
| Alertas | Fallos, SLA, eventos anómalos y errores repetidos. |
| Reporting | Consultas read-only, agregación simple y digest periódicos. |
| Soporte | Ingreso, categorización inicial, asignación y escalamiento. |
| Sincronizaciones no críticas | Herramientas auxiliares y sistemas externos. |

## Regla de autoridad del dato

Cada workflow debe declarar tres cosas antes de construirse:

1. **Quién emite la señal.**
2. **Qué sistema es la fuente de verdad.**
3. **Qué efectos puede ejecutar n8n sin crear un estado paralelo.**

Ejemplo:

```text
payment.approved
Emisor: backend
Fuente de verdad: backend + proveedor de pago
n8n puede: notificar y registrar resultado de entrega
n8n no puede: aprobar el pago, modificar el importe ni crear una liquidación
```

## Frontera de decisión

```mermaid
flowchart TD
    A[Nuevo proceso] --> B{¿Puede fallar, repetirse o retrasarse sin comprometer dinero, inventario, autorización, pedido o seguridad crítica?}
    B -- No --> C[Permanece en backend / core]
    B -- Sí --> D{¿Aporta valor integrar, notificar, coordinar o reducir trabajo manual?}
    D -- Sí --> E[Buen candidato para n8n]
    D -- No --> F[No automatizar todavía]
```

## Señales para migrar un workflow a código propio

Un workflow no se migra por moda. Se reconsidera cuando aparecen señales objetivas:

- volumen que supera el costo o la capacidad operativa de n8n;
- latencia incompatible con el proceso;
- criticidad que exige garantías más fuertes;
- necesidad de pruebas unitarias y contractuales más profundas;
- lógica de dominio compleja que no debería duplicarse fuera del backend;
- mantenimiento difícil o frecuentes regresiones;
- necesidad de escalado independiente.

La arquitectura permite empezar con automatización rápida y extraerla después únicamente cuando exista evidencia.
