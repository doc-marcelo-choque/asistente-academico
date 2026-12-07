---
name: generar-ensayo
description: >-
  Ejecuta el workflow completo para redactar y dar formato APA 7 a un ensayo
  académico argumentativo en Google Docs mediante googleDrive y googleDocs MCP.
  Se activa con /generar-ensayo o cuando el estudiante solicita elaborar un
  ensayo universitario.
---

# Skill / Workflow: Generar Ensayo Académico (`/generar-ensayo`)

> **Nota de compatibilidad Antigravity:** Esta Skill expone como comando nativo `/generar-ensayo` el flujo documentado en [generar-ensayo.md](../../workflows/generar-ensayo.md), garantizando compatibilidad con el sistema moderno de Skills de Antigravity IDE.

## Condiciones de activación

- El usuario invoca `/generar-ensayo` o solicita elaborar un ensayo académico, crítico o argumentativo en Google Docs.

## Procedimiento de ejecución

Lee y ejecuta en orden los **16 pasos** definidos en [../../workflows/generar-ensayo.md](../../workflows/generar-ensayo.md), utilizando:

1. Configuraciones permanentes: `configuracion/estudiante.json`, `configuracion/universidad.json` y `configuracion/formato.json`.
2. Plantilla estructural: `plantillas/ensayo.md` y `plantillas/portada.md`.
3. Skills modulares: `documentos-apa7`, `generar-portadas`, `referencias-bibliograficas` (y `generar-tablas` / `generar-graficas` si corresponde), cerrando con `verificar-documentos`.

## Restricciones y validación

- Aplicar estrictamente las cuatro reglas de `.agents/rules/`.
- Comprobar el documento final mediante `googleDocs` → `read_doc` y devolver el `documentId` junto con su enlace clicable.
