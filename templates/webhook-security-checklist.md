# Webhook security checklist

- [ ] HTTPS obligatorio.
- [ ] El emisor está identificado.
- [ ] La autenticidad se valida con secreto, firma HMAC o mecanismo equivalente según criticidad.
- [ ] El timestamp forma parte de la validación cuando corresponde.
- [ ] Existe ventana temporal para reducir replay.
- [ ] `event_id` único y deduplicable.
- [ ] El secreto no viaja en query string.
- [ ] El secreto no se registra en logs.
- [ ] Existe rotación de credenciales.
- [ ] Los ambientes usan secretos separados.
- [ ] Hay rate limiting o protección equivalente.
- [ ] El tamaño máximo del payload está limitado.
- [ ] `schema_version` se valida.
- [ ] Se rechazan campos o formatos no soportados según contrato.
- [ ] El workflow no confía en IDs libres para autorización multi-tenant.
