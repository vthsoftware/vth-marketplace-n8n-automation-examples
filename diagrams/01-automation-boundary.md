# Automation boundary

```mermaid
flowchart TB
    subgraph Channels[Canales y entradas]
        L[Landing / formularios]
        PW[Panel vendedor]
        MW[Marketplace web]
        API[Integraciones autorizadas]
    end

    subgraph Core[Backend / core autoritativo]
        ID[Identidad y permisos]
        SELL[Vendedores]
        ORD[Pedidos]
        PAY[Pagos]
        INV[Inventario]
        FIN[Comisiones / ledger]
    end

    subgraph Events[Contratos]
        EV[API + eventos + webhooks protegidos]
    end

    subgraph Automation[n8n / orquestación]
        LEADS[Leads]
        ONB[Onboarding]
        NOTIF[Notificaciones]
        CRM[CRM follow-up]
        ALERT[Alertas]
        REPORT[Reporting]
        STOCK[Stock bajo]
        SUPPORT[Soporte]
    end

    subgraph External[Sistemas operativos]
        CRMAPI[CRM]
        MSG[Proveedor de notificaciones]
        TKT[Ticketing]
        OPS[Canales internos]
    end

    Channels --> Core
    Core --> EV
    EV --> Automation
    Automation --> External

    PAY -. fuente de verdad .-> EV
    INV -. fuente de verdad .-> EV
    ORD -. fuente de verdad .-> EV
```

La línea principal es deliberada: n8n reacciona a contratos del core; no reemplaza pagos, inventario, pedidos ni autorización.
