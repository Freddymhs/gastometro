# Backlog — Gastometro

Backlog F1 ("PROTEGIDO" — mínimo que entrega valor real, ver `docs/_CONCEPTO.md`) desglosado en 9 fases.

## Fases

| Fase                                     | Nombre                             | Prioridad | Dependencias   |
| ---------------------------------------- | ---------------------------------- | --------- | -------------- |
| [FASE_0](./FASE_0_BASE.md)               | Base — dependencias + schemas      | Alta      | —              |
| [FASE_1](./FASE_1_PERSISTENCIA_DEXIE.md) | Persistencia Dexie                 | Alta      | FASE_0         |
| [FASE_2](./FASE_2_RESOURCE_CRUD.md)      | Resource CRUD                      | Alta      | FASE_1         |
| [FASE_3](./FASE_3_CONSUMPTION_EVENTS.md) | Consumption Events                 | Alta      | FASE_2         |
| [FASE_4](./FASE_4_CONCIENCIA.md)         | Conciencia (remaining + breakdown) | Alta      | FASE_3         |
| [FASE_5](./FASE_5_PREDICCION.md)         | Predicción (proyección + gráfico)  | Alta      | FASE_4         |
| [FASE_6](./FASE_6_PWA_OFFLINE.md)        | PWA offline                        | Media     | FASE_2         |
| [FASE_7](./FASE_7_TESTING_E2E.md)        | Testing E2E                        | Alta      | FASE_1..6      |
| [FASE_8](./FASE_8_DEPLOY_NETLIFY.md)     | Deploy Netlify                     | Media     | FASE_6, FASE_7 |

**Regla F1** (`docs/_CONCEPTO.md`): si alguna tarea tienta a agregar multi-unidad, sync o múltiples métodos de proyección, esa tarea va a F2 — no se mete en este backlog.

## Diagramas de Referencia

| Archivo                                | Tipo       | Contenido             |
| -------------------------------------- | ---------- | --------------------- |
| `../diagrams/DIAGRAMAS_COMPONENTES.md` | Flowcharts | Topología del sistema |

Este diagrama es referencia estructural estable. Las fases lo referencian pero no lo repiten. Actualizar solo ante cambios de topología (agregar/quitar servicios o cambiar frontera cliente/servidor).

## Decisiones Tecnicas

Carpeta `../decisions/` — documentar aquí decisiones arquitectónicas cuando surjan durante el desarrollo.
Formato: `DECISION_[TEMA].md` — explica el POR QUE, no el QUE.

## Validación de Flujos

| Archivo       | Propósito                                                       |
| ------------- | --------------------------------------------------------------- |
| `../flows.md` | Flujos de usuario documentados manualmente. Guía para QA y E2E. |

Llenar después de probar cada feature. Usar como referencia con `/tools:testing:run-browser-testing`.
