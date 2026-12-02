# FASE 7: TESTING E2E — cerrar la suite completa

**Status**: ⏸️ PENDIENTE
**Prioridad**: Alta
**Dependencias**: FASE_1, FASE_2, FASE_3, FASE_4, FASE_5, FASE_6

## Orden de ejecución

1. Tarea 1 y Tarea 2 — independientes entre sí, pueden ir en paralelo.
2. Tarea 3 — depende de 1 y 2 (verificación integradora, al final).

## Tareas

### Tarea 1: Tests de componentes clave (reemplazan el placeholder del template)

- Archivo: `src/App.test.tsx` (modificar/reemplazar), `src/components/*.test.tsx` (crear)
- Que hacer: RTL para `ResourceForm` (validación Zod bloquea submit inválido), `ResourceList` (render de items), `ConsumptionEventForm` (submit exitoso persiste evento).

### Tarea 2: Flujo E2E completo — crear recurso → registrar evento → ver predicción

- Archivo: `e2e/consumo-tracker.spec.ts` (crear), `e2e/home.spec.ts` (adaptar o eliminar — el smoke genérico del template ya no aplica a la home real)
- Que hacer: 1 flujo E2E Playwright cubriendo el happy path completo de F1 según `docs/_CONCEPTO.md`.

### Tarea 3: Verificar que CI recoge todo sin cambios adicionales

- Que hacer: `npm run test:run` + `npm run test:e2e` localmente, confirmar que `.github/workflows/ci.yml` corre ambos jobs en verde sin modificaciones al workflow.

## Criterios de Aceptacion

- [ ] `npm run test:run` pasa con tests reales (no el placeholder del template)
- [ ] `npm run test:e2e` pasa el flujo completo crear → registrar → ver predicción
- [ ] CI en verde
