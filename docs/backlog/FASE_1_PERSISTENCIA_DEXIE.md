# FASE 1: PERSISTENCIA DEXIE — IndexedDB local-first

**Status**: ⏸️ PENDIENTE
**Prioridad**: Alta
**Dependencias**: FASE_0

## Orden de ejecución

1. Tarea 1 — define las tablas que Tarea 2 usa.
2. Tarea 2 — depende de 1 (repository opera sobre la DB).
3. Tarea 3 — depende de 2 (hooks reactivos envuelven el repository).

## Tareas

### Tarea 1: Clase Dexie con tablas `resources` y `events`

- Archivo: `src/lib/db/database.ts` (crear)
- Que hacer: extender `Dexie`, `version(1).stores({ resources: 'id, createdAt', events: 'id, resourceId, timestamp' })`. Tipar las tablas con `Resource` / `ConsumptionEvent` de `schemas.ts` (FASE_0).

### Tarea 2: Repository — funciones CRUD

- Archivo: `src/lib/db/repository.ts` (crear)
- Que hacer: funciones async puras sobre la DB de la Tarea 1 (`createResource`, `updateResource`, `deleteResource`, `addEvent`, `deleteEvent`). IDs nuevos con `crypto.randomUUID()` — regla global: nunca `Date.now()`/`Math.random()` en hooks/handlers.

### Tarea 3: Hooks reactivos con `dexie-react-hooks`

- Archivo: `src/lib/hooks/useResources.ts`, `src/lib/hooks/useEvents.ts` (crear)
- Que hacer: envolver `useLiveQuery` sobre el repository de la Tarea 2 — `useResources()`, `useResource(id)`, `useEventsForResource(id)`. Estado derivado de Dexie, no duplicado en Zustand.

## Criterios de Aceptacion

- [ ] `GastometroDB` abre sin error en dev (visible en DevTools > Application > IndexedDB)
- [ ] `repository.ts` cubre CRUD completo de `Resource` y `ConsumptionEvent`
- [ ] Los hooks reflejan cambios en tiempo real (liveQuery) sin refetch manual
