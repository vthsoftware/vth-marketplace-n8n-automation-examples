# Event to automation flow

```mermaid
sequenceDiagram
    participant B as Backend / sistema autorizado
    participant N as n8n Webhook
    participant G as Idempotency Store / Gateway
    participant A as Adaptador externo
    participant O as Auditoría

    B->>N: Evento firmado + event_id + correlation_id
    N->>N: Validar envelope, versión y autenticidad
    N->>G: check-and-lock(event_id, workflow)
    G-->>N: acquired = true / false
    N->>N: Evaluar decisión explícita

    alt Evento duplicado
        N-->>B: 200 duplicate-safe
    else Evento nuevo
        N->>A: Ejecutar efecto no crítico
        alt Efecto exitoso
            A-->>N: success
            N->>O: registrar success
            N-->>B: 200 accepted
        else Fallo transitorio
            A-->>N: timeout / 429 / 5xx
            N->>O: registrar failed + attempt
            N-->>B: respuesta según política
        end
    end
```
