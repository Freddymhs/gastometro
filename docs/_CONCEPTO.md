# Concepto Inicial del Proyecto

> Documento de origen — no editar. Refleja la idea original con la que se generó el backlog.
> Fecha: 2026-07-15

---

# concept-consumo-tracker

> Draft de concepto. Generado con `/work:resume:new-project` (cascada de stack cruzada contra norte + gaps).
> Scope de esta sesion: SOLO este archivo. No se clono template, no se registro en resume.json, no hay git.

## Proposito

PWA generica de **tracking de consumo/agotamiento con prediccion**. El usuario le da nombre a un
objeto (un recurso finito), le asigna un presupuesto en una unidad (tiempo: seg/min/horas, o conteo
crudo: "veces"), y va registrando cada uso contra ese presupuesto con una etiqueta de en-que-lo-gasto.

Lo que entrega:

1. **Conciencia** — donde se va el recurso (breakdown por etiqueta: bañarse, cocinar, etc.).
2. **Prediccion** — a este ritmo cuanto queda y cuanto vas a gastar en un periodo futuro.

La clave es que **no importa el dominio**. Es una formula: recurso finito + eventos de consumo
discretos -> saber a donde va + predecir el futuro. Un balon de gas, horas de bateria, creditos de
una app, sesiones de algo. El motor es el mismo.

## Que es / que no es

**Es:**

- Herramienta diagnostica/generica, single-user, offline-first.
- Local a un dispositivo (los datos viven en el navegador via IndexedDB).
- Una formula reutilizable, no un tracker atado a un solo tipo de objeto.

**No es (v1):**

- No tiene cuentas ni login.
- No sincroniza entre dispositivos.
- No tiene backend ni base de datos remota.
- No manda notificaciones push.
- No es un tracker de un dominio fijo (no es "app de gas" ni "app de tiempo") — es generico.

## Modelo de dominio

**Resource** (el objeto que se agota)

- `id`
- `name` — ej "balon de gas"
- `budget` — cantidad total inicial (numero)
- `unit` — unidad del presupuesto: `seconds | minutes | hours | count` ("veces")
- `createdAt`

**ConsumptionEvent** (cada uso registrado)

- `id`
- `resourceId` — FK al Resource
- `amount` — cuanto se consumio, misma unidad que el Resource
- `label` — en que se gasto ("bañarme", "cocinar")
- `timestamp`

**Derivados (no se guardan, se calculan):**

- `remaining` = `budget - sum(events.amount)`
- `rate` = consumo por unidad de tiempo (total consumido / tiempo transcurrido, o media movil)
- `runsOutIn` = `remaining / rate` -> "te quedan ~N dias/usos al ritmo actual"
- `futureUsage(periodo)` = `rate * periodo` -> "el proximo mes vas a gastar ~X"
- `breakdownByLabel` = suma de consumo agrupada por etiqueta -> el "donde se va"

## Fases

### F1 — PROTEGIDO (minimo que entrega valor real)

Todo local, sin backend. La formula entera se valida aca.

- CRUD de un Resource (crear con nombre + presupuesto + unidad).
- Registrar ConsumptionEvents (amount + label + timestamp).
- Ver `remaining` + `breakdownByLabel` (conciencia).
- Proyeccion lineal simple: `rate` -> `runsOutIn` + `futureUsage`, graficada con Recharts
  (linea historica de consumo + linea punteada de proyeccion).
- Persistencia local con Dexie (offline real).
- PWA instalable + funciona offline (vite-plugin-pwa).
- `navigator.storage.persist()` al arrancar -> pide storage persistente para que el browser NO
  desaloje la IndexedDB bajo presion de espacio.
- Tests: motor de prediccion (logica pura), componentes clave (RTL), 1 flujo E2E (Playwright).

**Regla F1:** si el stack tienta a agregar mas (multi-unidad, sync, multiples metodos de proyeccion),
va a fase >=2. F1 chico o no se shippea.

### F2 — refinamiento

- Multiples unidades + conversion (ej registrar en minutos un presupuesto en horas).
- Metodos de proyeccion alternativos (media movil vs lineal, comparar).
- Export/import de datos (JSON) — respaldo sin backend.
- Mejor viz (rangos, escenarios optimista/pesimista).

### F3 — opcional, difiere el fork backend

- Sync multi-device via backend (la opcion B/C que se difirio en Decision 1).
- **Aca se practica el norte backend** (Node/Nest + Postgres, auth). Solo si el proyecto lo justifica.

## Stack (con fuente de cada decision)

Cada tech marcada por origen: `[norte]` aspiracional (wishlist del resume) · `[gap]` cierra debilidad
de entrevista real (interview-gaps.yaml) · `[feature]` lo pide la idea · `[research]` sin señal personal.

| Capa         | Eleccion                                                                      | Fuente                                            |
| ------------ | ----------------------------------------------------------------------------- | ------------------------------------------------- |
| Base         | React + Vite + TypeScript                                                     | `[feature]`                                       |
| PWA          | vite-plugin-pwa                                                               | `[feature]`                                       |
| Persistencia | Local-only IndexedDB via **Dexie.js** (liveQuery reactivo)                    | `[feature]` / `[research]`                        |
| Client-state | **Zustand** (solo estado de UI; los datos son reactivos desde Dexie)          | `[norte]`                                         |
| UI + styling | **Tailwind** + componentes propios                                            | `[norte]` (frontend-perf / Core Web Vitals)       |
| Charts       | **Recharts** (historico + proyeccion)                                         | `[feature]`                                       |
| Fecha/tiempo | **date-fns** (diffs, rate por dia, proyeccion futura, conversion de unidades) | `[feature]` / `[research]`                        |
| Forms        | **React Hook Form + Zod** (Zod tambien tipa/valida records de Dexie)          | `[norte]` RHF · `[gap]` TS                        |
| Testing      | **Vitest + RTL + Playwright** (E2E)                                           | `[norte]` + `[gap]` (Testing recurrente en slugs) |
| Routing      | React Router (minimo, casi single-view en F1)                                 | —                                                 |

**Arquitectura:** SPA Vite local-first. Sin server-state, sin auth, sin deploy backend (Decision 1 = A).

## Practice-wishlist del proyecto

Tech que ESTE proyecto practica para crecer hacia el norte / cerrar gaps:

- **Testing** (Vitest, RTL, Playwright E2E) — `[norte]`+`[gap]`, el mas fuerte. La logica de prediccion
  es matematica pura = alto valor de test, TDD-able.
- **React Hook Form** — `[norte]` (esta en wishlist del resume).
- **Zod** — `[gap]` TS-tipos: una fuente para tipo + validacion runtime.
- **Zustand** — `[norte]` client-state moderno.
- **Dexie / IndexedDB / offline-first** — `[feature]`/`[research]`, patron PWA local-first.
- **Tailwind + Core Web Vitals / Lighthouse** — `[norte]` frontend-perf (bundle chico, sin CSS runtime).
- **a11y WCAG** — `[norte]`, componentes handroll accesibles.

## Durabilidad de datos (local-only)

Local-only NO significa fragil. Aclaraciones:

- **El build/deploy NO borra la data.** IndexedDB vive en el navegador del usuario, atada al origin
  (dominio). El deploy reemplaza el codigo de la app, nunca la DB del dispositivo. Sobrevive cada deploy.
- **Offline-first ya cubierto:** vite-plugin-pwa cachea el app-shell (carga sin red) + Dexie/IndexedDB
  (lee/escribe local). Cero dependencia de internet.
- **Cuando SI se puede perder** (no por deploy): usuario limpia datos del sitio, eviction del browser
  por presion de storage, incognito, otro dispositivo/navegador. Mitigaciones:
  - F1: `navigator.storage.persist()` -> evita el eviction.
  - F2: export/import JSON -> respaldo manual.
  - F3: sync backend (opcion diferida) -> durabilidad multi-device. Firebase/Firestore seria una via
    (cache local + sync nube), pero es backend: cuentas, costo, red, vendor lock-in. Solo si
    multi-device se vuelve requisito real. Contradice la Decision 1 si se mete en F1.

## Fuera de alcance v1

Cuentas, login, sync multi-device, backend, base remota, notificaciones push, categorias compartidas,
colaboracion, multi-unidad con conversion (va F2), export/import (va F2).

## Proximos pasos

- Backlog granular (fases -> tareas): `/work:create-backlog` leyendo este concepto.
- Registro definitivo en resume.json (draft `published:false` + practice-wishlist): via `/work:resume:sync`
  o el flujo de `/work:resume:new-project` cuando F1 tenga codigo real.
- Scaffold: template-first (`Freddymhs/template-*`) comparando contra las decisiones de arriba.
