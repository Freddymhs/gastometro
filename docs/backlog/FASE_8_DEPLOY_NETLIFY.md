# FASE 8: DEPLOY NETLIFY

**Status**: ⏸️ PENDIENTE
**Prioridad**: Media
**Dependencias**: FASE_6, FASE_7

## Orden de ejecución

1. Tarea 1 — el archivo de config nace primero.
2. Tarea 2 — depende de 1 (documenta el archivo creado).

## Tareas

### Tarea 1: `netlify.toml`

- Archivo: `netlify.toml` (crear)
- Que hacer: `build.command = "npm run build"`, `build.publish = "dist"`, redirect SPA `/* -> /index.html 200`, header `no-cache` para `sw.js` (el service worker nunca debe servirse desde cache stale).

### Tarea 2: Documentar el deploy manual

- Archivo: `README.md` (modificar)
- Que hacer: sección "Deploy" — conectar el repo a Netlify es una acción manual del usuario (requiere su cuenta/credenciales), no automatizable por el agente. Documentar los pasos: importar repo, confirmar build command/publish dir (ya en `netlify.toml`), variables de entorno si aplican (ninguna por ahora — sin backend).

## Criterios de Aceptacion

- [ ] `netlify.toml` presente y correcto (build/publish/redirects)
- [ ] README documenta los pasos de deploy manual a Netlify
