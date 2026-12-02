# FASE 0: BASE — Dependencias y esquema de dominio

**Status**: ⏸️ PENDIENTE
**Prioridad**: Alta
**Dependencias**: ninguna

## Orden de ejecución

1. Tarea 1 — instala las dependencias que Tarea 2 y 3 necesitan.
2. Tarea 2 — crea las carpetas donde Tarea 3 escribe el archivo.
3. Tarea 3 — depende de 1 y 2.

## Tareas

### Tarea 1: Instalar dependencias runtime del proyecto

- Archivo: `package.json` (modificar)
- Que hacer: `npm install dexie dexie-react-hooks zustand recharts react-hook-form @hookform/resolvers zod date-fns react-router-dom` — versiones estables actuales, sin fijar exactas a mano.
- Referencia: `docs/_CONCEPTO.md` sección "Stack".

### Tarea 2: Crear estructura de carpetas de dominio en `src/lib/`

- Archivo: `src/lib/db/`, `src/lib/domain/`, `src/lib/prediction/`, `src/lib/hooks/` (crear)
- Que hacer: reemplazar `src/lib/.gitkeep` por la primera implementación real (Tarea 3 y fases siguientes). Un archivo = una responsabilidad (schemas, db, prediction, hooks en carpetas separadas).

### Tarea 3: Definir schemas Zod + tipos de dominio

- Archivo: `src/lib/domain/schemas.ts` (crear)
- Que hacer: Zod schema para `Resource` (`id`, `name`, `budget`, `unit`, `createdAt`) y `ConsumptionEvent` (`id`, `resourceId`, `amount`, `label`, `timestamp`). `unit` como enum `seconds | minutes | hours | count`. Inferir tipos TS con `z.infer` — una sola fuente para tipo + validación runtime (SSOT).
- Referencia: `docs/_CONCEPTO.md` sección "Modelo de dominio".

## Criterios de Aceptacion

- [ ] `npm install` corre sin errores, `package.json` refleja las nuevas dependencias
- [ ] `src/lib/domain/schemas.ts` exporta `Resource`, `ConsumptionEvent`, `Unit` tipados con Zod
- [ ] `npm run type-check` pasa
