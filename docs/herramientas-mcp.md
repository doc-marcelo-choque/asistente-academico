# Referencia Técnica de Herramientas MCP Oficiales

Este documento detalla las herramientas reales expuestas por los servidores MCP oficiales de Google configurados en el proyecto, sus parámetros principales, conversiones de unidades para normas académicas y limitaciones técnicas verificadas.

---

## 1. Servidor `googleDrive` (`https://drivemcp.googleapis.com/mcp/v1`)

### Herramientas utilizadas por el asistente académico

| Herramienta | Propósito en el proyecto | Parámetros clave reales |
| :--- | :--- | :--- |
| `create_file` | Crear un documento nativo en blanco de Google Docs. | `title` *(requerido)*, `contentMimeType: "application/vnd.google-apps.document"`, `parentId` *(opcional)*. *(Nota: el campo `mimeType` está deprecado; usar siempre `contentMimeType`)*. |
| `copy_file` | Clonar una plantilla institucional cuando `universidad.json` define `plantilla_google_docs_id`. | `fileId` *(requerido)*, `title`, `parentId`. |
| `get_file_metadata` | Verificar existencia, `mimeType`, estado `trashed` y obtener `viewUrl`. | `fileId` *(requerido)*, `excludeContentSnippets: true`, `includeRichMetadata`. |
| `search_files` | Localizar documentos o carpetas por consulta estructurada. | `query` (p. ej. `title contains 'Informe' and mimeType = 'application/vnd.google-apps.document' and trashed = false`), `pageSize`, `excludeContentSnippets`. |
| `list_recent_files` | Listar archivos recientes del usuario para pruebas de conectividad. | `pageSize`, `orderBy` (`recency`, `lastModified`, `lastModifiedByMe`), `excludeContentSnippets`. |

### Otras herramientas disponibles en el esquema del servidor
`read_file_content`, `download_file_content`, `update_file`, `upload_file_revision`, `trash_file`, `share_file`, `get_file_permissions`, `request_access`, `list_file_revisions`, `list_shared_drives`, `get_shared_drive_metadata`, `add_comment_reply` y `resolve_comment_thread`. *(Las herramientas destructivas o de compartición como `trash_file` y `share_file` nunca se ejecutan sin instrucción explícita del usuario).*

---

## 2. Servidor `googleDocs` (`https://docsmcp.googleapis.com/mcp/v1`)

### 2.1. `read_doc`
Recupera la representación JSON completa del documento (`documents.get` en Google Docs REST API v1).
- **Parámetros:**
  - `documentId` *(string, requerido)*: Identificador del documento (igual al `id` devuelto por `googleDrive`).
  - `commentsIncluded` *(boolean, opcional)*: Si es `true`, incluye comentarios en la respuesta.

### 2.2. `update_doc`
Ejecuta modificaciones atómicas por lotes (`documents.batchUpdate` en Google Docs REST API v1). Si una sola operación del arreglo `requests` es inválida, ninguna se aplica.
- **Parámetros:**
  - `documentId` *(string, requerido)*.
  - `requests` *(array de objetos Request, requerido)*.
  - `writeControl` *(objeto opcional)*: `requiredRevisionId` o `targetRevisionId`.

#### Operaciones principales de `requests` empleadas en el proyecto

| Operación | Uso académico | Campos principales |
| :--- | :--- | :--- |
| `updateDocumentStyle` | Definir hoja A4 y márgenes de `2,54 cm`. | `documentStyle` (`pageSize`, `marginTop`, `marginBottom`, `marginLeft`, `marginRight`), `fields`. |
| `insertText` | Insertar portada, títulos, párrafos y contenido de celdas. | `text` (usar saltos de línea reales `\n`), `location: { index }` o `endOfSegmentLocation: {}`. |
| `replaceAllText` | Sustituir marcadores `{{CAMPO}}` al usar plantilla institucional. | `containsText: { text, matchCase }`, `replaceText`. |
| `insertPageBreak` | Separar portada, resumen, índice, referencias y anexos. | `location: { index }` o `endOfSegmentLocation: {}`. |
| `updateParagraphStyle` | Alinear títulos, aplicar interlineado doble y sangría de primera línea o sangría francesa. | `range: { startIndex, endIndex }`, `paragraphStyle` (`namedStyleType`, `alignment`, `lineSpacing`, `indentFirstLine`, `indentStart`, `spaceAbove`, `spaceBelow`), `fields`. |
| `updateTextStyle` | Aplicar fuente `Times New Roman`, tamaño `12 PT`, negrita y cursiva. | `range: { startIndex, endIndex }`, `textStyle` (`weightedFontFamily`, `fontSize`, `bold`, `italic`, `link`), `fields`. |
| `insertTable` | Crear tablas nativas editables. | `rows`, `columns`, `location: { index }` o `endOfSegmentLocation: {}`. |
| `updateTableCellStyle` | Configurar bordes APA 7 o sombreado de encabezados y relleno interno. | `tableRange` o `tableStartLocation`, `tableCellStyle` (`backgroundColor`, `borderTop`, `borderBottom`, `borderLeft`, `borderRight`, `paddingTop`, etc.), `fields`. |
| `updateTableColumnProperties` | Ajustar anchos exactos de columnas en puntos (`PT`). | `tableStartLocation`, `columnIndices`, `tableColumnProperties: { width, widthType: "FIXED_WIDTH" }`, `fields`. |
| `updateTableRowStyle` | Evitar cortes de fila entre páginas (`preventOverflow: true`). | `tableStartLocation`, `rowIndices`, `tableRowStyle`, `fields`. |
| `pinTableHeaderRows` | Repetir encabezados si la tabla ocupa más de una página. | `tableStartLocation`, `pinnedHeaderRowsCount: 1`. |
| `createParagraphBullets` | Listas de objetivos específicos o ítems con viñetas/numeración. | `range`, `bulletPreset` (`BULLET_DISC_CIRCLE_SQUARE`, `NUMBERED_DECIMAL_ALPHA_ROMAN`). |
| `insertInlineImage` | Insertar escudos o gráficas alojadas en una URL pública. | `uri` *(pública, <= 2 kB)*, `objectSize`, `location`. |

---

## 3. Tabla de conversión tipográfica y geométrica (`formato.json` → Google Docs API)

La API de Google Docs expresa dimensiones físicas en **puntos tipográficos (`PT`)**, donde `1 pulgada = 2,54 cm = 72 PT` (`1 cm ≈ 28,3465 PT`):

| Parámetro en `formato.json` | Valor académico | Equivalencia en `update_doc` |
| :--- | :--- | :--- |
| `pagina.tamano = "A4"` *(institucional)* | `21,0 × 29,7 cm` | `width: 595.28 PT`, `height: 841.89 PT` |
| Márgenes (`2,54 cm` en los 4 lados) | `2,54 cm` | `72 PT` (`marginTop`, `marginBottom`, `marginLeft`, `marginRight`) |
| Ancho útil de escritura en A4 | `15,92 cm` | `451.28 PT` (`595.28 - 144`) |
| `texto.tamano_pt` | `12 pt` | `fontSize: { magnitude: 12, unit: "PT" }` |
| `texto.interlineado = 2.0` | Doble | `lineSpacing: 200` |
| `texto.sangria_primera_linea_cm = 1.27` | `1,27 cm` | `indentFirstLine: { magnitude: 36, unit: "PT" }`, `indentStart: { magnitude: 0, unit: "PT" }` |
| `referencias.sangria_francesa_cm = 1.27` | `1,27 cm` colgante | `indentStart: { magnitude: 36, unit: "PT" }`, `indentFirstLine: { magnitude: 0, unit: "PT" }` |

---

## 4. Reglas críticas de indexación en `update_doc`

1. **Índice 0 reservado:** El índice `0` del cuerpo (`body`) contiene un `sectionBreak`. La primera posición válida para insertar o estilizar texto es `index: 1` (`startIndex: 1`).
2. **Unidades UTF-16:** Todos los índices se miden en unidades de código UTF-16. Caracteres del español (`á, é, í, ó, ú, ñ, ¿, ¡`) ocupan `1` unidad UTF-16 (a diferencia de sus 2 bytes en UTF-8).
3. **Inserciones en orden inverso:** Cuando un lote inserta textos en múltiples posiciones (como las celdas de una tabla recién creada), las operaciones `insertText` deben ordenarse del **índice mayor al índice menor** para que las primeras inserciones no desplacen las posiciones de las siguientes.
4. **Anatomía de índices en una tabla vacía (`R` filas × `C` columnas):**
   - Si `insertTable` se invoca en `location: { index: K }`, Google Docs inserta un salto de línea previo en `K` y el elemento `table` inicia en `tableStartLocation: { index: K + 1 }`.
   - Cada fila añade `1` unidad de apertura y cada celda vacía ocupa `2` unidades (apertura de celda + párrafo vacío `\n`).

---

## 5. Limitaciones reales y operaciones no soportadas por los MCP actuales

| Operación académica | Estado en MCP oficial | Comportamiento requerido del asistente |
| :--- | :--- | :--- |
| **Numeración automática de páginas (`1, 2, 3...`)** | **Parcial / No soportada dinámicamente:** `createHeader` crea el encabezado, pero la API REST de Google Docs no posee una solicitud `insertPageNumber`. | Conservarla si se copia `plantilla_google_docs_id`, o reportarla como elemento pendiente para agregar en 1 clic (`Insertar > Números de página`). |
| **Generación nativa de gráficas desde datos** | **No soportada:** ni `googleDocs` ni `googleDrive` MCP renderizan gráficos estadísticos a partir de tablas. `insertInlineImage` solo acepta URLs públicas HTTP/HTTPS existentes (`<= 2 kB`). | Informar la limitación antes de actuar, no afirmar nunca que se insertó una gráfica inexistente y ofrecer tabla de datos nativa + espacio reservado o inserción desde URL pública provista por el usuario. |
| **Índice automático paginado nativo** | **No soportado por API:** Google Docs REST API puede leer `TableOfContents`, pero no ofrece `insertTableOfContents` en `batchUpdate`. | Redactar el índice estructural de secciones y orientar al estudiante para vincular paginación dinámica en `Insertar > Índice` si lo requiere. |
