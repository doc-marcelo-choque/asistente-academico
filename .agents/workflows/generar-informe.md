---
description: Flujo de trabajo estandarizado de 16 pasos para generar un informe académico universitario en Google Docs mediante MCP.
---

# Workflow: Generar Informe Académico

Ejecuta este procedimiento ordenado para producir un informe universitario completo en Google Docs respetando las reglas de `.agents/rules/` y coordinando las Skills de `.agents/skills/`.

## Procedimiento paso a paso

1. **Interpretar la solicitud:** Analizar el tema, alcance, instrucciones particulares del docente, extensión estimada y requerimientos de tablas o gráficas indicados por el usuario.
2. **Recuperar los datos permanentes:** Leer `configuracion/estudiante.json`, `configuracion/universidad.json`, `configuracion/formato.json` y `plantillas/informe.md`.
3. **Identificar los datos variables faltantes:** Contrastar la solicitud con los archivos de configuración para detectar únicamente qué campos indispensables de portada o contenido faltan (materia, título del informe, docente, fecha de presentación, gestión académica).
4. **Solicitar únicamente información indispensable:** Si falta algún dato crítico o fuente bibliográfica requerida, pedirlo en una sola consulta breve sin repetir datos ya existentes en los JSON.
5. **Verificar la disponibilidad de los MCP:** Comprobar los esquemas reales y conectividad de `googleDrive` y `googleDocs`. Si ocurre un error de autorización (`401` / `Unauthorized`), detener el flujo e informar el error original sin usar alternativas.
6. **Planificar la estructura del documento:** Organizar el esquema del informe según `plantillas/informe.md` (Portada, Introducción, Objetivos general y específicos, Marco teórico, Desarrollo, Resultados o análisis, Conclusiones, Referencias bibliográficas y Anexos opcionales).
7. **Crear el documento mediante Google Drive MCP:** Invocar `googleDrive` → `copy_file` si existe `plantilla_google_docs_id` en `universidad.json`, o `googleDrive` → `create_file` (`contentMimeType: "application/vnd.google-apps.document"`) para crear el documento nativo.
8. **Generar la portada:** Aplicar la Skill `generar-portadas` con datos permanentes y variables, centrada y cerrada con salto de página independiente (`insertPageBreak`).
9. **Redactar las secciones:** Desarrollar e insertar mediante `googleDocs` → `update_doc` la Introducción, Objetivos, Marco teórico, Desarrollo, Resultados/análisis y Conclusiones con rigor universitario y precisión conceptual.
10. **Aplicar formato académico:** Configurar hoja A4 (`595.28 × 841.89 PT`), márgenes de `2,54 cm` (`72 PT`), fuente `Times New Roman` `12 PT`, interlineado doble (`200`), jerarquía de títulos APA 7 y sangría de primera línea de `1,27 cm` (`36 PT`) en los párrafos del cuerpo.
11. **Insertar tablas:** Cuando el informe incluya datos comparativos o resultados tabulares, aplicar la Skill `generar-tablas` para construir tablas nativas editables con numeración, título en cursiva, encabezados en negrita y nota al pie.
12. **Insertar gráficas cuando exista soporte:** Si se solicitan gráficas, aplicar la Skill `generar-graficas`; insertar con `insertInlineImage` únicamente si existe una URI pública verificada, o informar la limitación técnica proponiendo las alternativas documentadas para aprobación del usuario.
13. **Incorporar citaciones y referencias:** Aplicar la Skill `referencias-bibliograficas` para integrar citas narrativas/parentéticas verificables y la sección **Referencias** ordenada alfabéticamente con sangría francesa (`1,27 cm`).
14. **Leer nuevamente el documento:** Invocar `googleDocs` → `read_doc` (y `googleDrive` → `get_file_metadata`) sobre el documento generado.
15. **Validar el resultado:** Ejecutar la auditoría de `verificar-documentos`, comprobando estructura, estilos, tablas, referencias e identificando con transparencia elementos verificados, pendientes y no soportados.
16. **Entregar el enlace final:** Presentar al estudiante el identificador (`documentId`), el enlace directo clicable a Google Docs y el resumen de verificación recordándole revisar el documento antes de su entrega.
