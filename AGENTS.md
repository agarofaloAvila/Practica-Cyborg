# Practica-Cyborg

## Agent skills

### Issue tracker

Issues y specs viven en GitHub Issues de `agarofaloAvila/Practica-Cyborg`, vía el CLI `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Las cinco etiquetas de fábrica: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: un `GLOSSARY.md` y `docs/adr/` en la raíz del repo. See `docs/agents/domain.md`.

### Flujo de trabajo

`/wayfinder` → `/to-spec` → `/to-tickets` → implementar → revisión humana. Épicas como milestones, etiquetas `spec` y `ticket`, sin roles. See `docs/agents/flujo.md`.

## Reglas

- **No se escribe código sin un ticket.** Todo trabajo de implementación parte de un issue con la etiqueta `ticket`.
- **Registro de historias de usuario.** Cada vez que se publica un spec con `/to-spec`, agrega al final de `docs/historias-de-usuario.md` una sección con sus historias, siguiendo el formato de ese archivo. Después de `/to-tickets`, completa los números de ticket de esa sección.
- **Un ticket, una rama, un PR.** Rama `tipo/NN-slug` desde `main`; el PR dice `Closes #N`.
- **Ningún agente mergea.** Una persona revisa el diff y mergea.
