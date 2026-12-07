---
name: verificar-documentos
description: >-
  Audita y comprueba mediante las herramientas MCP de lectura (googleDocs
  read_doc y googleDrive get_file_metadata) la existencia, portada, secciones,
  tablas, figuras, referencias, formato APA 7 e integridad de un documento en
  Google Docs, clasificando elementos verificados, pendientes y no soportados.
---

# Skill: Verificar Documentos Académicos en Google Docs

## Descripción

Ejecuta una auditoría estructural, tipográfica y de integridad académica sobre cualquier documento de Google Docs empleando exclusivamente las herramientas de lectura de `googleDrive` MCP y `googleDocs` MCP, generando un dictamen claro que distingue entre **elementos verificados**, **elementos pendientes** y **operaciones no soportadas por MCP**.

## Condiciones de activación

- Obligatoriamente como paso final después de crear o modificar cualquier documento académico con `update_doc`.
- Cuando el usuario solicita revisar, auditar o validar un documento existente en Google Docs mediante su ID o enlace.

## Procedimiento de ejecución

1. **Comprobar existencia y metadatos en Drive (`googleDrive` → `get_file_metadata`):**
   - Verificar que el `fileId` exista, no esté en la papelera (`trashed: false`), tenga `mimeType: "application/vnd.google-apps.document"` y recuperar su `title` y `viewUrl`.
2. **Leer el árbol completo del documento (`googleDocs` → `read_doc`):**
   - Obtener el JSON estructural completo (`tabs[0].documentTab.body.content`, `documentStyle`, `namedStyles`, `inlineObjects`, `headers`, `footers`).
3. **Auditar los nueve criterios de calidad:**
   - **Existencia y título del archivo:** Coincidencia del título del documento con el trabajo solicitado.
   - **Portada:** Presencia de datos del estudiante/universidad (sin datos inventados ni marcadores `{{...}}`), alineación `CENTER` y salto de página (`pageBreak`) al finalizar si `portada.pagina_independiente` es `true`.
   - **Secciones y jerarquía:** Presencia de todas las secciones exigidas por la plantilla (`informe`, `ensayo` o `monografía`) con niveles de título APA 7 adecuados.
   - **Formato de página y texto:**
     - `pageSize`: A4 (`~595.28 × 841.89 PT`) según `configuracion/formato.json`.
     - Márgenes: `72 PT` (`2,54 cm`) en `marginTop`, `marginBottom`, `marginLeft` y `marginRight`.
     - Fuente y tamaño: `Times New Roman` `12 PT` en párrafos y títulos.
     - Interlineado: `lineSpacing: 200` en párrafos del cuerpo y portada.
     - Sangría de primera línea: `indentFirstLine: 36 PT` (`1,27 cm`) en párrafos regulares del cuerpo.
   - **Tablas:** Presencia de elementos `table` nativos, rótulo `Tabla N` en negrita, título descriptivo en cursiva, fila de encabezado en negrita (`tableHeader: true`), sin celdas desfasadas.
   - **Figuras / Gráficas:** Confirmar si existen elementos reales `inlineObjectElement`; nunca reportar como insertada una figura que solo tenga texto o marcador reservado.
   - **Referencias bibliográficas:** Sección **Referencias**, orden alfabético, sangría francesa (`indentStart: 36 PT`, `indentFirstLine: 0 PT`), correspondencia con citas del texto e identificación explícita de cualquier entrada `[PENDIENTE DE VERIFICACIÓN BIBLIOGRÁFICA]`.
   - **Integridad del contenido:** Ausencia de texto truncado, rangos de negrita/cursiva desbordados hacia párrafos vecinos o datos simulados sin rotular.
4. **Emitir reporte clasificado en tres categorías:**
   - **Elementos verificados:** Comprobados directamente en el JSON devuelto por `read_doc` y `get_file_metadata`.
   - **Elementos pendientes por parte del usuario:** Datos institucionales/personales dejados en blanco en `configuracion/*.json`, referencias por contrastar o inserción manual de gráficos/numeración.
   - **Operaciones no soportadas por MCP:** Limitaciones técnicas reales de las APIs MCP (p. ej., inserción de campo dinámico autonumérico `PAGE_NUMBER` o generación nativa de gráficos estadísticos sin URI pública).

## Restricciones

- No dar por válido ningún cambio basándose solo en la respuesta vacía `{}` de `update_doc`; la verificación exige leer el estado real mediante `read_doc`.
- No ocultar errores de formato ni limitaciones técnicas; si se detecta un desajuste corregible mediante `update_doc` (p. ej., un margen o sangría faltante), corregirlo y volver a leer con `read_doc` antes de entregar.

## Criterios de validación

- Se invocaron efectivamente `get_file_metadata` y/o `read_doc` sobre el `documentId` objetivo.
- El informe final incluye las tres categorías (**Verificados**, **Pendientes**, **No soportados**) junto con el `documentId` y el enlace clicable del documento.
