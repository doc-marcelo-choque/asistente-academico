---
name: generar-informe
description: >-
  Ejecuta el workflow completo de 16 pasos para generar un informe académico
  universitario en Google Docs mediante googleDrive y googleDocs MCP. Se activa
  al escribir /generar-informe o cuando el estudiante pide elaborar un informe
  académico o técnico completo.
---

# Skill / Workflow: Generar Informe Académico (`/generar-informe`)

> **Nota de compatibilidad Antigravity:** En la versión actual de Antigravity IDE, los flujos en `.agents/workflows/*.md` están deprecados a favor de Skills en `.agents/skills/<nombre>/SKILL.md`, las cuales habilitan invocación directa con `/generar-informe` y descubrimiento semántico. Esta Skill ejecuta íntegramente el procedimiento definido en [generar-informe.md](../../workflows/generar-informe.md).

## Condiciones de activación

- El usuario invoca `/generar-informe` o solicita crear un informe académico, de laboratorio o de investigación en Google Docs.

## Procedimiento de ejecución

Lee y ejecuta en orden estricto los **16 pasos** especificados en [../../workflows/generar-informe.md](../../workflows/generar-informe.md), apoyándote en:

1. Configuraciones permanentes: `configuracion/estudiante.json`, `configuracion/universidad.json` y `configuracion/formato.json`.
2. Plantilla estructural: `plantillas/informe.md` y `plantillas/portada.md`.
3. Skills modulares: `documentos-apa7`, `generar-portadas`, `generar-tablas`, `generar-graficas`, `referencias-bibliograficas` y `verificar-documentos`.

## Restricciones y validación

- Cumplir estrictamente `.agents/rules/uso-mcp.md`, `.agents/rules/formato-academico.md`, `.agents/rules/integridad-academica.md` y `.agents/rules/seguridad.md`.
- Verificar el documento con `googleDocs` → `read_doc` en los pasos 14–15 antes de entregar el `documentId` y enlace final en el paso 16.
