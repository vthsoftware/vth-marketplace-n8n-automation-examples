# Automation readiness scorecard

Puntuar cada dimensión de 0 a 2.

| Dimensión | 0 | 1 | 2 |
|---|---|---|---|
| Problema | No definido | Parcial | Claro y medible |
| Fuente de verdad | Ambigua | Parcial | Explícita |
| Contrato | Informal | Parcial | Versionado |
| Idempotencia | No existe | Parcial | Durable |
| Seguridad | Insuficiente | Básica | Proporcional al riesgo |
| Observabilidad | Ninguna | Parcial | Métricas y auditoría |
| Reintentos | Ciegos | Limitados | Clasificados por tipo de fallo |
| Replay | No contemplado | Manual informal | Controlado y auditable |
| FinOps | No medido | Estimado | Medido y revisable |
| Gate de activación | No existe | Implícito | Explícito |

## Interpretación

- **0–7:** No activar.
- **8–13:** Requiere controles adicionales.
- **14–17:** Apto para piloto controlado.
- **18–20:** Preparado para operación, sujeto a pruebas del entorno.

El score no reemplaza revisión técnica ni de seguridad.
