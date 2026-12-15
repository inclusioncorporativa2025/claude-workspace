# Workspace de la empresa

Apps: `gescor`, `iamcor`, `NormaCor`, `Timecor`. Cada repo puede tener su propio CLAUDE.md con lo específico.

## Convenciones comunes
- Idioma: respuestas, commits y comentarios en español.
- Commits: Conventional Commits (`feat(ámbito): ...`, `fix(ámbito): ...`).
- Cambios mínimos: no refactorizar ni reescribir archivos enteros sin necesidad.
- No commitear secretos (`.env`, credenciales).
- Antes de tocar código compartido entre apps, avisar del impacto.

## Git
- Rama de trabajo: `feat/<app>-…` o `fix/<app>-…`. Nunca commits directos en `main`.
- Commit y push solo cuando la persona lo pida.
- Al terminar, abrir PR. Nunca hacer merge.

## Proyectos nuevos
- App: React. Landing informativa: Next.js. Base de datos: MySQL.

## SQL y base de datos
- Antes de tocar cualquier SQL (migraciones, ALTER/CREATE/DROP, INSERT/UPDATE/DELETE, semillas): mira primero la BBDD real y pregunta antes de escribir o ejecutar nada. Sigue la skill `bbdd-antes-de-sql`.
- Las lecturas (SELECT, SHOW, DESCRIBE) no necesitan permiso.

## Skills
- Las de empresa viven en `.claude/skills/` de este workspace y se versionan con el repo.
- Las de una sola app, en `<repo>/.claude/skills/`.
- Las personales, en `~/.claude/skills/`.
