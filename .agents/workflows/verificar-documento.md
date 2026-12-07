---
description: Flujo de trabajo de auditoría para comprobar un documento existente en Google Docs mediante herramientas MCP de lectura.
---

# Workflow: Verificar Documento Académico

Audita un documento universitario ya existente en Google Docs sin alterar su contenido (salvo que el usuario solicite correcciones posteriores), empleando exclusivamente herramientas MCP de lectura.

## Procedimiento paso a paso

1. **Obtener el identificador del documento:** Extraer el `documentId` del enlace de Google Docs proporcionado por el usuario o localizarlo por título mediante `googleDrive` → `search_files` (`mimeType = 'application/vnd.google-apps.document'`).
2. **Cargar parámetros de referencia:** Leer `configuracion/estudiante.json`, `configuracion/universidad.json` y `configuracion/formato.json` para conocer las reglas exactas de formato e identidad esperadas.
3. **Verificar disponibilidad MCP y metadatos en Drive:** Invocar `googleDrive` → `get_file_metadata` (`fileId`, `excludeContentSnippets: true`) para confirmar existencia, propietario, estado fuera de papelera y `viewUrl`. Si falla la autorización, detenerse e informar el error original.
4. **Leer estructura completa en Google Docs:** Invocar `googleDocs` → `read_doc` (`documentId`, `commentsIncluded: true`).
5. **Ejecutar lista de comprobación de `verificar-documentos`:**
   - **Portada:** Datos permanentes correctos, ausencia de campos inventados o marcadores residuales, centrado y salto de página.
   - **Página y márgenes:** Tamaño A4 (`595.28 × 841.89 PT`) y márgenes de `72 PT` (`2,54 cm`) en los cuatro lados.
   - **Tipografía y párrafos:** Fuente `Times New Roman` `12 PT`, interlineado doble (`200`), alineación izquierda (`START`) y sangría de primera línea (`36 PT`) donde corresponde.
   - **Secciones y títulos:** Coherencia con la plantilla respectiva (`informe.md`, `ensayo.md` o `monografia.md`) y niveles de título APA 7.
   - **Tablas y figuras:** Estructura nativa de tablas, encabezados en negrita, numeración y títulos en cursiva, existencia real de `inlineObjectElement` para figuras.
   - **Citaciones y referencias:** Correspondencia 1 a 1 entre citas del cuerpo y sección **Referencias**, orden alfabético y sangría francesa (`indentStart: 36 PT`, `indentFirstLine: 0 PT`).
   - **Integridad académica:** Identificación de datos simulados y ausencia de referencias sin verificar.
6. **Emitir informe estructurado:** Presentar el diagnóstico dividido en:
   - **Elementos verificados**
   - **Elementos pendientes o con observaciones**
   - **Operaciones no soportadas por MCP**
   Incluir el `documentId` y el enlace clicable al documento revisado.
