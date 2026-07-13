# 06 — Roadmap y prioridades de workflows

Los ocho workflows pertenecen a una misma plataforma, pero no deben implementarse todos al mismo tiempo. Cada uno requiere una señal operativa y una fuente autoritativa disponibles.

| Fase | Workflows | Gate para avanzar |
|---|---|---|
| Fase 0 — Validación | WF-01 + WF-04 + WF-06 | Landing/formulario activos, seguimiento real y CRM operativo. |
| Fase 1 — Primeros vendedores | WF-02 | Backend de vendedores y estados reales disponibles. |
| Fase 2 — Primeras transacciones | WF-03 | Pedidos y pagos externos confirmados de forma segura e idempotente en backend. |
| Fase 3 — Operación creciente | WF-05 + WF-07 | Volumen suficiente para justificar alertas, cooldown y seguimiento. |
| Fase 4 — Soporte estructurado | WF-08 | Canal de tickets y necesidad real de clasificación/escalamiento. |

## Prioridad técnica

1. Definir contratos de eventos y autenticidad de webhooks.
2. Implementar idempotencia, auditoría y manejo de fallos.
3. Activar WF-01 y WF-04 para captación y seguimiento comercial.
4. Agregar WF-06 cuando el equipo necesite un digest operativo periódico.
5. Activar WF-02 cuando el backend emita estados reales de vendedor.
6. Activar WF-03 únicamente después de tener pagos y pedidos autoritativos.
7. Incorporar WF-05 y WF-07 con volumen suficiente para evitar alertas innecesarias.
8. Incorporar WF-08 cuando soporte tenga un canal estructurado.

## Qué no construir demasiado pronto

- colas y workers complejos sin volumen;
- IA autónoma para aprobar vendedores, devolver dinero o modificar pedidos;
- sincronización masiva con ERP sin demanda real;
- dashboards complejos cuando un digest read-only alcanza;
- motor de reglas completo dentro de n8n;
- acceso directo a la base productiva para acelerar integraciones.

## Gate de extracción a código

Para cada workflow se debe volver a evaluar n8n cuando aparezcan dos o más de estas señales:

- criticidad creciente;
- alta frecuencia de ejecución;
- costo desproporcionado;
- latencia exigente;
- lógica difícil de probar;
- acoplamiento con reglas de dominio;
- mantenimiento complejo;
- necesidad de escalado independiente.
