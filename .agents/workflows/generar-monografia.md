---
description: Flujo de trabajo para estructurar y generar una monografía universitaria completa en Google Docs mediante MCP.
---

# Workflow: Generar Monografía Universitaria

Guía la elaboración estructurada de una monografía de investigación documental o aplicada en Google Docs utilizando exclusivamente los servidores oficiales `googleDrive` MCP y `googleDocs` MCP.

## Procedimiento paso a paso

1. **Interpretar la solicitud:** Identificar el tema de investigación, alcance (compilación documental, análisis de experiencias o investigación aplicada), enfoque metodológico e instrucciones específicas de la cátedra.
2. **Recuperar los datos permanentes:** Leer `configuracion/estudiante.json`, `configuracion/universidad.json`, `configuracion/formato.json` y `plantillas/monografia.md`.
3. **Identificar los datos variables faltantes:** Determinar qué datos variables faltan (materia/módulo, título de la monografía, docente/tutor, fecha de presentación, gestión académica, inclusión o no de sección metodológica y anexos).
4. **Solicitar únicamente información indispensable:** Requerir en un único mensaje conciso los datos variables indispensables y las fuentes base del estudiante, sin repetir datos ya presentes en los JSON.
5. **Verificar la disponibilidad de los MCP:** Comprobar acceso a `googleDrive` y `googleDocs`; detenerse e informar el error exacto si falla la autorización.
6. **Planificar la estructura capitular:** Organizar los apartados según `plantillas/monografia.md`: Portada, Resumen (*Abstract* y palabras clave), Índice estructural, Introducción, Planteamiento del problema (con pregunta de investigación y justificación), Objetivos (general y específicos), Marco teórico (con subsecciones jerárquicas APA 7), Metodología (cuando corresponda), Desarrollo capitular, Discusión, Conclusiones, Referencias bibliográficas y Anexos.
7. **Crear el documento mediante Google Drive MCP:** Usar `googleDrive` → `copy_file` si existe `plantilla_google_docs_id` o `create_file` (`application/vnd.google-apps.document`).
8. **Generar la portada:** Construir la primera página independiente mediante `generar-portadas` seguida de salto de página (`insertPageBreak`).
9. **Redactar secciones preliminares y capítulos:**
   - Insertar el **Resumen** en página propia (máximo 250 palabras, sin sangría en primera línea, seguido de *Palabras clave:* con sangría de `1,27 cm`).
   - Insertar la estructura del **Índice** organizada por capítulos y subcapítulos (indicando si los números de página finales deben actualizarse en Google Docs mediante `Insertar > Índice`).
   - Redactar e insertar mediante lotes ordenados en `googleDocs` → `update_doc` los capítulos desde Introducción hasta Conclusiones y Anexos.
10. **Aplicar formato académico:** Configurar hoja A4 (`595.28 × 841.89 PT`), márgenes de `2,54 cm` (`72 PT`), `Times New Roman` `12 PT`, interlineado doble (`200`), niveles de encabezado APA 7 (Niveles 1 a 3/4) y sangría de primera línea (`36 PT`) en párrafos del cuerpo.
11. **Insertar tablas:** Construir matrices de operacionalización, cuadros comparativos o síntesis de hallazgos con `generar-tablas`.
12. **Insertar gráficas cuando exista soporte:** Gestionar figuras estadísticas con `generar-graficas`, aplicando `insertInlineImage` solo ante URIs públicas válidas o proponiendo las alternativas aprobadas por el usuario.
13. **Incorporar citaciones y referencias:** Aplicar `referencias-bibliograficas` con verificación estricta de fuentes, citas narrativas/parentéticas y sección **Referencias** en página nueva con orden alfabético y sangría francesa (`36 PT`).
14. **Leer nuevamente el documento:** Invocar `googleDocs` → `read_doc` sobre el documento completo.
15. **Validar el resultado:** Ejecutar la auditoría integral de `verificar-documentos` distinguiendo elementos verificados, pendientes (como actualización de paginación del índice y numeración dinámica de páginas) y no soportados.
16. **Entregar el enlace final:** Entregar al estudiante el `documentId`, el enlace directo a Google Docs y la lista de verificación previa a la defensa o presentación.
