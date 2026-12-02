# FASE 3: CONSUMPTION EVENTS — registrar cada uso contra el presupuesto

**Status**: ⏸️ PENDIENTE
**Prioridad**: Alta
**Dependencias**: FASE_2

## Orden de ejecución

1. Tarea 1 y Tarea 2 — independientes entre sí, pueden ir en paralelo.
2. Tarea 3 — depende de 1 y 2 (compone ambos en la vista de detalle).

## Tareas

### Tarea 1: Formulario registrar ConsumptionEvent

- Archivo: `src/components/ConsumptionEventForm.tsx` (crear)
- Que hacer: RHF + `zodResolver(ConsumptionEventSchema)` (FASE_0). `timestamp` capturado en el handler de submit, nunca en el cuerpo del render/hook (regla global — `Date.now()` en render se marca impuro por `react-hooks/purity`). `amount` validado `> 0`.

### Tarea 2: Listado de eventos por Resource

- Archivo: `src/components/ConsumptionEventList.tsx` (crear)
- Que hacer: `useEventsForResource(resourceId)` (FASE_1), ordenar por `timestamp` descendente, mostrar `amount` + `label` + fecha formateada con `date-fns`.

### Tarea 3: Vista de detalle de un Resource

- Archivo: `src/components/ResourceDetail.tsx` (crear), `src/App.tsx` (modificar)
- Que hacer: al seleccionar un Resource de `ResourceList` (FASE_2), mostrar su detalle con el form + listado de eventos de esta fase.

## Criterios de Aceptacion

- [ ] Registrar un evento persiste en Dexie y aparece en el listado sin refresh manual (liveQuery)
- [ ] El `timestamp` no se genera dentro del cuerpo de un componente o hook — solo en el handler del evento
