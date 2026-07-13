# Workflow design checklist

## Problema y responsabilidad

- [ ] ¿El problema operativo está claramente definido?
- [ ] ¿Existe una razón concreta para automatizarlo?
- [ ] ¿Está definida la fuente de verdad de cada dato?
- [ ] ¿Se confirmó que el workflow no sustituye una regla crítica del backend?

## Contrato

- [ ] `event_id` estable.
- [ ] `event_type` definido.
- [ ] `schema_version` definida.
- [ ] `occurred_at` presente.
- [ ] `correlation_id` presente.
- [ ] Payload mínimo y sin datos innecesarios.

## Confiabilidad

- [ ] Idempotencia antes de efectos externos.
- [ ] Reintentos solo para fallos transitorios.
- [ ] Backoff y máximo de intentos.
- [ ] Fallos parciales tratados de forma explícita.
- [ ] Replay controlado.

## Seguridad

- [ ] Autenticidad del trigger.
- [ ] Protección contra replay cuando corresponda.
- [ ] Secretos fuera del JSON y repositorio.
- [ ] Tokens de mínimo privilegio.
- [ ] Aislamiento multi-tenant respetado.
- [ ] Logs sin secretos ni PII excesiva.

## Operación

- [ ] Métricas mínimas definidas.
- [ ] Auditoría de ejecución.
- [ ] Canal de alerta ante fallos.
- [ ] Política de retención.
- [ ] Costo esperado y criterio de extracción a código.
