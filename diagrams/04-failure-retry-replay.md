# Failure, retry and replay

```mermaid
flowchart TD
    A[Acción externa] --> B{Resultado}
    B -- Éxito --> C[Audit: success]
    B -- 4xx funcional --> D[Audit: rejected / no retry]
    B -- 429, timeout o 5xx --> E{Intentos disponibles}
    E -- Sí --> F[Backoff progresivo]
    F --> A
    E -- No --> G[Failure record / review queue]
    G --> H{Replay autorizado?}
    H -- No --> I[Cerrar con seguimiento]
    H -- Sí --> J[Verificar si el efecto ya ocurrió]
    J --> K{Efecto ya aplicado?}
    K -- Sí --> L[Marcar duplicate-safe]
    K -- No --> M[Reprocesar solo el paso fallido]
```
