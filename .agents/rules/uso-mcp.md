---
trigger: always_on
description: Reglas obligatorias para el uso exclusivo y verificado de los servidores MCP oficiales de Google Drive y Google Docs.
---

# Regla: Uso Estricto de Servidores MCP Oficiales

Esta regla rige todas las operaciones de creación, consulta, copia, edición y verificación de documentos dentro del proyecto `asistente-academico`.

## 1. Asignación de responsabilidades por servidor MCP

- **`googleDrive` MCP (`drivemcp.googleapis.com`):** Utilizar exclusivamente para crear documentos nuevos (`create_file` con `contentMimeType: "application/vnd.google-apps.document"`), copiar plantillas institucionales (`copy_file`), buscar archivos o carpetas (`search_files`, `list_recent_files`) y consultar metadatos (`get_file_metadata`).
- **`googleDocs` MCP (`docsmcp.googleapis.com`):** Utilizar exclusivamente para leer la estructura, contenido y estilos de un documento (`read_doc`) y para aplicar inserciones, ediciones y formato por lotes (`update_doc`).

## 2. Descubrimiento previo y fidelidad de esquemas

- Antes de invocar cualquier herramienta MCP por primera vez en una sesión, consultar el esquema real disponible en el entorno de Antigravity para confirmar sus parámetros exactos.
- **No inventar nombres de herramientas, suboperaciones ni parámetros** que no existan en los esquemas reales de `googleDrive` o `googleDocs`.
- En `googleDocs` → `update_doc`:
  - Recordar que el índice `0` del cuerpo corresponde al salto de sección inicial; toda inserción al inicio del cuerpo debe comenzar en `index: 1`.
  - Calcular todos los rangos (`startIndex`, `endIndex`) en **unidades de código UTF-16**.
  - Al encadenar múltiples inserciones posicionales (como celdas de una tabla), ordenarlas desde el **índice más alto hacia el índice más bajo** para evitar desplazamientos de índices.

## 3. Prohibición de mecanismos alternativos

- **Prohibido** ejecutar comandos de terminal o CLI (`gdrive`, `gdocs`, `gwscli`, `curl`, `Invoke-RestMethod`) para crear, leer o modificar documentos de Google Workspace.
- **Prohibido** utilizar scripts en Python, Node.js u otros lenguajes para interactuar con las APIs de Google o generar archivos `.docx` / `.pdf` como sustituto de Google Docs.
- **Prohibido** utilizar automatización del navegador para crear o editar documentos.
- **Prohibido** instalar o invocar plugins alternativos de terceros no autorizados cuando se requiera operar mediante MCP.

## 4. Manejo de errores y bloqueos

- Si una llamada MCP devuelve un error de autenticación o permisos (`401 Unauthorized`, `Unauthorized: rejected by transport`, `403 Forbidden`, `insufficient_scope` o error de red/transporte), **detener inmediatamente la operación**.
- Informar al usuario el **mensaje de error original exacto** y orientar sobre cómo verificar su token o permisos según `docs/solucion-problemas.md`, **sin recurrir jamás a mecanismos alternativos**.

## 5. Verificación posterior y entrega obligatoria

- Después de cualquier modificación con `googleDocs` → `update_doc`, invocar obligatoriamente `googleDocs` → `read_doc` para comprobar que el contenido, la estructura, las tablas y los estilos fueron aplicados sin errores ni desajustes de rango.
- En toda respuesta final donde se cree o actualice un documento, devolver siempre:
  1. **Identificador del documento (`documentId` / `id`).**
  2. **Enlace directo clicable (`https://docs.google.com/document/d/<ID>/edit` o `viewUrl`).**
