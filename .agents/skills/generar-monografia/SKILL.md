---
name: generar-monografia
description: >-
  Ejecuta el workflow completo para estructurar y generar una monografía
  universitaria en Google Docs mediante googleDrive y googleDocs MCP. Se activa
  con /generar-monografia o cuando el estudiante solicita elaborar una
  monografía académica.
---

# Skill / Workflow: Generar Monografía Universitaria (`/generar-monografia`)

> **Nota de compatibilidad Antigravity:** Esta Skill expone como comando nativo `/generar-monografia` el flujo documentado en [generar-monografia.md](../../workflows/generar-monografia.md), garantizando soporte completo en la instalación actual de Antigravity IDE.

## Condiciones de activación

- El usuario invoca `/generar-monografia` o solicita desarrollar una monografía de compilación, análisis o investigación en Google Docs.

## Procedimiento de ejecución

Lee y ejecuta en orden los **16 pasos** definidos en [../../workflows/generar-monografia.md](../../workflows/generar-monografia.md), utilizando:

1. Configuraciones permanentes: `configuracion/estudiante.json`, `configuracion/universidad.json` y `configuracion/formato.json`.
2. Plantilla estructural: `plantillas/monografia.md` y `plantillas/portada.md`.
3. Skills modulares: `documentos-apa7`, `generar-portadas`, `generar-tablas`, `generar-graficas`, `referencias-bibliograficas` y `verificar-documentos`.

## Restricciones y validación

- Respetar estrictamente todas las reglas en `.agents/rules/`.
- Auditar el resultado con `googleDocs` → `read_doc` antes de entregar el `documentId`, enlace final y reporte de elementos verificados, pendientes y no soportados.
