# 05 — Reconstrucción e importación en n8n

## Objetivo de los JSON

Cada carpeta de `workflows/` incluye un archivo `workflow.example.json`. Estos archivos conservan:

- trigger;
- validación del envelope;
- transformaciones principales;
- llamadas a adaptadores mediante HTTP;
- respuesta o cierre de ejecución;
- notas de seguridad y autoridad del dato.

No incluyen credenciales ni endpoints privados.

## Cómo importarlos

1. Abrir n8n.
2. Importar el archivo JSON desde la interfaz correspondiente.
3. Revisar que el workflow permanezca inactivo.
4. Configurar variables de entorno o sustituirlas por credenciales/nodos propios.
5. Definir persistencia durable para idempotencia y auditoría, y comprobar que el gateway respete los contratos de respuesta documentados abajo.
6. Configurar autenticidad del webhook antes de exponerlo.
7. Probar con los payloads de `contracts/examples/`.
8. Validar errores, duplicados y reintentos antes de activar.

## Variables utilizadas

```text
AUTOMATION_GATEWAY_BASE_URL
AUTOMATION_SERVICE_TOKEN
CRM_API_BASE_URL
BACKEND_READ_API_BASE_URL
NOTIFICATION_API_BASE_URL
ALERTING_API_BASE_URL
TICKETING_API_BASE_URL
```

## Por qué se usa un Automation Gateway conceptual

Varios workflows necesitan idempotencia, auditoría o cooldown. En vez de incrustar una tecnología concreta, los JSON llaman a un contrato de gateway:

```text
POST /automation/idempotency/check-and-lock
POST /automation/audit
POST /automation/cooldown/check-and-lock
```

La implementación puede resolverse con una API interna y persistencia durable. El repositorio no ata el diseño a una base de datos o proveedor particular.


## Contratos mínimos de respuesta del gateway

Los JSON toman decisiones explícitas a partir de respuestas pequeñas y estables. Para que los workflows funcionen sin ambigüedad, los adaptadores deben respetar estos contratos mínimos.

### Idempotencia

```json
{
  "acquired": true,
  "duplicate": false,
  "key": "workflow:event_id"
}
```

- `acquired: true`: el workflow puede continuar.
- `acquired: false`: el workflow responde como duplicado seguro y no repite efectos externos.

### Cooldown

```json
{
  "acquired": true,
  "suppressed": false,
  "retry_after_seconds": 0
}
```

- `acquired: true`: la alerta o notificación puede continuar.
- `acquired: false`: se registra la supresión y se cierra sin repetir el aviso.

El campo `acquired` es obligatorio y booleano en ambos contratos. Un gateway que devuelva otra forma debe adaptarse antes de activar los workflows.

## Adaptadores

Los nodos HTTP representan fronteras claras:

```text
n8n → CRM API
n8n → Notification API
n8n → Alerting API
n8n → Ticketing API
n8n → Backend Read API
```

En una implementación real, esos adaptadores pueden reemplazarse por nodos nativos, servicios internos o proveedores externos, siempre que se mantengan autenticación, mínimo privilegio, idempotencia y trazabilidad.

## Pruebas mínimas antes de activar

- evento válido;
- evento inválido;
- `schema_version` no soportada;
- duplicado exacto;
- proveedor temporalmente caído;
- respuesta 429;
- fallo parcial;
- payload demasiado grande;
- timestamp antiguo;
- tenant incorrecto;
- token revocado.

## Nota sobre compatibilidad

Los JSON están construidos con nodos core de n8n y una estructura de exportación estándar. Dependiendo de la versión instalada, n8n puede ajustar internamente metadatos o versiones de nodo al importar. La lógica y los contratos quedan documentados en los README de cada workflow para facilitar cualquier ajuste.
