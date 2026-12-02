# FASE 2: RESOURCE CRUD — crear/editar/eliminar el recurso finito

**Status**: ⏸️ PENDIENTE
**Prioridad**: Alta
**Dependencias**: FASE_1

## Orden de ejecución

1. Tarea 1 y Tarea 2 — independientes entre sí, pueden ir en paralelo.
2. Tarea 3 — depende de 1 y 2 (compone ambos en la vista principal).

## Tareas

### Tarea 1: Formulario crear/editar Resource

- Archivo: `src/components/ResourceForm.tsx` (crear)
- Que hacer: `useForm` + `zodResolver(ResourceSchema)` (FASE_0). Submit llama `createResource`/`updateResource` del repository (FASE_1).
- Referencia: `docs/_CONCEPTO.md` — Resource: `name`, `budget`, `unit`.

### Tarea 2: Listado de Resources

- Archivo: `src/components/ResourceList.tsx` (crear)
- Que hacer: `useResources()` (FASE_1), mostrar `name` + `budget` + `unit`, botón eliminar → `deleteResource`.

### Tarea 3: Vista principal que compone ambos

- Archivo: `src/App.tsx` (modificar)
- Que hacer: reemplazar el contenido de ejemplo del template (`App.tsx` actual) por `ResourceList` + `ResourceForm`. React Router mínimo — casi single-view en F1 (sin rutas anidadas todavía).

## Criterios de Aceptacion

- [ ] Crear/editar/eliminar Resource funciona end-to-end contra Dexie
- [ ] Validación Zod bloquea submit inválido (`budget <= 0`, `name` vacío)
- [ ] `npm run lint` y `npm run type-check` pasan
