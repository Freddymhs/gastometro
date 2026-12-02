# FASE 5: PREDICCION — proyección lineal + gráfico

**Status**: ⏸️ PENDIENTE
**Prioridad**: Alta
**Dependencias**: FASE_4

## Orden de ejecución

1. Tarea 1 — motor de proyección, base de todo lo siguiente.
2. Tarea 2 — depende de 1 (los tests ejercitan la función).
3. Tarea 3 — depende de 1 (el gráfico consume `projection.ts`).
4. Tarea 4 — depende de 3 (integra el gráfico ya construido).

## Tareas

### Tarea 1: Motor de proyección lineal

- Archivo: `src/lib/prediction/projection.ts` (crear)
- Que hacer: `rate(events)` = total consumido / días transcurridos desde el primer evento (`date-fns` para el diff de días). `runsOutIn(remaining, rate)` = `remaining / rate`. `futureUsage(rate, periodo)` = `rate * periodo`. Lógica pura, sin React.
- Referencia: `docs/_CONCEPTO.md` sección "Derivados" — `rate`, `runsOutIn`, `futureUsage`.

### Tarea 2: Tests unitarios del motor de proyección

- Archivo: `src/lib/prediction/projection.test.ts` (crear)
- Que hacer: casos borde — sin eventos (`rate = 0`, `runsOutIn` indefinido o `null`), consumo constante, `remaining` negativo (recurso ya agotado). Esta es la lógica de mayor valor de test del proyecto (matemática pura, TDD-able).

### Tarea 3: Gráfico Recharts — histórico + proyección

- Archivo: `src/components/ProjectionChart.tsx` (crear)
- Que hacer: `LineChart` con serie histórica (consumo acumulado por fecha) + serie proyectada (línea punteada), eje X con fechas formateadas vía `date-fns`.

### Tarea 4: Integrar gráfico + texto de predicción en el detalle

- Archivo: `src/components/ResourceDetail.tsx` (modificar)
- Que hacer: renderizar `ProjectionChart` y el texto "te quedan ~N días/usos al ritmo actual" usando `runsOutIn` de la Tarea 1.

## Criterios de Aceptacion

- [ ] `projection.test.ts` cubre `rate`/`runsOutIn`/`futureUsage` con los casos borde de la Tarea 2
- [ ] El gráfico renderiza histórico + proyección punteada sin errores de consola
- [ ] El texto de predicción es visible en `ResourceDetail`
