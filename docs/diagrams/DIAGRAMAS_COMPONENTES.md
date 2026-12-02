# Diagramas de Componentes (Flowcharts)

Proposito: mapa estable del sistema. Actualizar solo si cambia topologia.

## Contexto (alto nivel)

```mermaid
flowchart LR
    User[Usuario] -->|interactua| Browser[Navegador]
    Browser -->|carga app-shell offline| SW[Service Worker\nWorkbox / vite-plugin-pwa]
    Browser -->|lee/escribe| IDB[(IndexedDB\nvia Dexie)]
    Browser -->|deploy estatico| Netlify[Netlify\nhosting estatico]

    Netlify -.->|sirve dist/ en cada visita| Browser
```

Sin backend, sin API propia, sin servicios externos — todo el estado vive en el dispositivo del usuario (Decision 1 = A, `docs/_CONCEPTO.md`).

## Componentes principales

```mermaid
flowchart TB
    subgraph Cliente["SPA (React + Vite)"]
        UI["Componentes\nResourceForm / ResourceList /\nConsumptionEventForm / ResourceDetail /\nProjectionChart"]
        Hooks["Hooks reactivos\nuseResources / useEventsForResource\n(dexie-react-hooks liveQuery)"]
        Pred["src/lib/prediction/\nremaining · breakdown · projection\n(logica pura, sin React)"]
        Zustand["Zustand\n(solo estado de UI)"]
    end

    subgraph Persistencia["src/lib/db/"]
        Repo["repository.ts\nCRUD Resource / ConsumptionEvent"]
        DB[("GastometroDB\n(Dexie sobre IndexedDB)")]
    end

    subgraph PWA["PWA shell"]
        SW["Service Worker\n(Workbox, autoUpdate)"]
        Manifest["manifest.webmanifest"]
    end

    UI --> Hooks
    UI --> Zustand
    UI --> Pred
    Hooks --> Repo
    Repo --> DB
    Pred --> Hooks
    SW -.->|cachea| UI
    Manifest -.->|instala como app| SW
```
