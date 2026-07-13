# Replay review checklist

Antes de reprocesar una ejecución:

- [ ] Identificar workflow y versión.
- [ ] Confirmar `event_id`.
- [ ] Confirmar `correlation_id`.
- [ ] Revisar último resultado.
- [ ] Determinar qué paso falló.
- [ ] Verificar si el efecto externo ya ocurrió.
- [ ] Confirmar que el replay no afecta dinero, stock o autorización sin control del backend.
- [ ] Registrar operador y motivo.
- [ ] Ejecutar solo el paso necesario cuando sea posible.
- [ ] Registrar resultado final.
- [ ] Revisar si el fallo requiere corrección estructural.
