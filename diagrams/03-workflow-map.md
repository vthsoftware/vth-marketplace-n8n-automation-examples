# Workflow map

```mermaid
flowchart LR
    subgraph Validation[Validación comercial]
        W1[WF-01 Lead Capture]
        W4[WF-04 CRM Follow-up]
        W6[WF-06 Reporting Digest]
    end

    subgraph Sellers[Vendedores]
        W2[WF-02 Seller Onboarding]
        W7[WF-07 Low Stock Alerts]
    end

    subgraph Transactions[Transacciones]
        W3[WF-03 Order Lifecycle Notifications]
    end

    subgraph Operations[Operación]
        W5[WF-05 Operational Alerts]
        W8[WF-08 Support Intake & Triage]
    end

    W1 --> W4
    W4 --> W6
    W2 --> W6
    W3 --> W6
    W5 --> W6
    W7 --> W5
    W8 --> W5
```
