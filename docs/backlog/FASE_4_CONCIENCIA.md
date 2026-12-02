# FASE 4: CONCIENCIA — remaining + breakdown por etiqueta

**Status**: ⏸️ PENDIENTE
**Prioridad**: Alta
**Dependencias**: FASE_3

## Orden de ejecución

1. Tarea 1 y Tarea 2 — funciones puras independientes, pueden ir en paralelo.
2. Tarea 3 — depende de 1 y 2 (la UI consume ambas).

## Tareas

### Tarea 1: Función pura `remaining`

- Archivo: `src/lib/prediction/remaining.ts` (crear)
- Que hacer: `remaining = budget - sum(events.amount)`. Función pura, sin dependencias de React — testeable en aislamiento.
- Referencia: `docs/_CONCEPTO.md` sección "Derivados".

### Tarea 2: Función pura `breakdownByLabel`

- Archivo: `src/lib/prediction/breakdown.ts` (crear)
- Que hacer: agrupar `amount` por `label` (reduce + `Object.fromEntries`, tramo corto y preciso). Devuelve el "dónde se va" el recurso.

### Tarea 3: Integrar en la vista de detalle

- Archivo: `src/components/ResourceDetail.tsx` (modificar)
- Que hacer: consumir `remaining()` y `breakdownByLabel()` sobre los eventos del Resource (FASE_1/3), renderizar breakdown como lista ordenada descendente por monto.

## Criterios de Aceptacion

- [ ] `remaining()` y `breakdownByLabel()` tienen tests unitarios (Vitest) cubriendo caso vacío y caso con eventos
- [ ] `ResourceDetail` muestra `remaining` actualizado reactivamente al registrar un evento
