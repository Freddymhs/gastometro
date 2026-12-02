# FASE 6: PWA OFFLINE — instalable + storage persistente

**Status**: ⏸️ PENDIENTE
**Prioridad**: Media
**Dependencias**: FASE_2

## Orden de ejecución

1. Tarea 1 — independiente, puede ir en paralelo con el resto de la fase.
2. Tarea 2 — depende de que exista la UI real (FASE_2 en adelante), no la demo del template.
3. Tarea 3 — depende de 2 (documenta lo verificado).

## Tareas

### Tarea 1: `navigator.storage.persist()` al arrancar

- Archivo: `src/main.tsx` (modificar)
- Que hacer: llamar `navigator.storage.persist()` en un efecto de arranque (no en el cuerpo del render). Loggear el resultado (`persisted: true/false`) con el logger centralizado del proyecto si existe; si no existe, crearlo antes de usar `console` directo (regla global — no `catch`/logging ad-hoc).
- Referencia: `docs/_CONCEPTO.md` sección "Durabilidad de datos" — evita eviction del browser bajo presión de storage.

### Tarea 2: Verificar manifest PWA y app-shell offline con la app real

- Archivo: `vite.config.ts` (revisar, ya configurado por el template), `public/` (iconos si faltan más allá de `favicon.svg`)
- Que hacer: `npm run build && npm run preview`, DevTools → Application → Service Worker, probar con Network throttling "Offline" que la app carga y Dexie sigue leyendo/escribiendo local.

### Tarea 3: Documentar el comportamiento offline en el README

- Archivo: `README.md` (modificar)
- Que hacer: sección "Instalar como PWA" / "Funciona offline" — qué verificó la Tarea 2 y cómo instalarla.

## Criterios de Aceptacion

- [ ] `navigator.storage.persist()` se llama una sola vez al arranque, no en cada render
- [ ] La app carga sin red tras la primera visita (verificado manualmente en DevTools)
- [ ] El README documenta el comportamiento offline
