---
name: documentos-apa7
description: >-
  Orquesta la creación, estructuración y aplicación de formato académico APA 7ª
  edición (con preferencias institucionales) en documentos nativos de Google
  Docs mediante los servidores MCP oficiales googleDrive y googleDocs. Úsala
  cuando el usuario solicite redactar, dar formato o estructurar un trabajo
  universitario (informe, ensayo, monografía o documento general).
---

# Skill: Documentos Académicos APA 7

## Descripción

Coordina el ciclo completo de producción documental universitaria en Google Docs: lectura de configuraciones locales, recopilación mínima de datos variables, creación o copia del documento mediante `googleDrive` MCP, aplicación rigurosa de estilos de página, párrafos y niveles de títulos mediante `googleDocs` MCP, articulación con las demás Skills (`generar-portadas`, `generar-tablas`, `generar-graficas`, `referencias-bibliograficas`) y verificación final con `verificar-documentos`.

## Condiciones de activación

- El usuario solicita crear o estructurar un documento universitario (informe, ensayo, monografía, marco teórico, propuesta o reporte) en Google Docs.
- El usuario pide aplicar normas APA 7 o el formato definido en `configuracion/formato.json` a un documento nuevo o existente.

## Procedimiento de ejecución

1. **Consultar configuraciones locales:**
   - Leer `configuracion/estudiante.json`, `configuracion/universidad.json` y `configuracion/formato.json`.
   - Leer la plantilla estructural correspondiente en `plantillas/` (`informe.md`, `ensayo.md`, `monografia.md` o `portada.md`).
2. **Interpretar la solicitud y detectar datos faltantes:**
   - Identificar los datos ya presentes en los JSON permanentes y en el mensaje del usuario.
   - Solicitar únicamente los datos variables indispensables que falten (materia, título, docente, fecha de presentación, gestión académica) sin volver a pedir datos ya registrados.
3. **Descubrir y comprobar disponibilidad MCP:**
   - Verificar los esquemas de `googleDrive` (`create_file`, `copy_file`, `get_file_metadata`) y `googleDocs` (`read_doc`, `update_doc`).
   - Si cualquier llamada devuelve error de autorización (`401` / `Unauthorized`), detenerse e informar el error original.
4. **Crear o instanciar el documento en Google Drive:**
   - Si `universidad.json` define `plantilla_google_docs_id` no vacío: invocar `googleDrive` → `copy_file` (`fileId`, `title`).
   - En caso contrario: invocar `googleDrive` → `create_file` con `title` descriptivo y `contentMimeType: "application/vnd.google-apps.document"`.
5. **Aplicar configuración de página e institucional (`googleDocs` → `update_doc`):**
   - Ejecutar `updateDocumentStyle` con tamaño **A4** (`width: 595.28 PT`, `height: 841.89 PT`, preferencia institucional de `formato.json`) y márgenes uniformes de `2,54 cm` (`72 PT` en `marginTop`, `marginBottom`, `marginLeft`, `marginRight`).
6. **Delegar y coordinar secciones especializadas:**
   - Aplicar `generar-portadas` para la primera página con salto de página independiente (`insertPageBreak`).
   - Estructurar secciones aplicando la jerarquía de títulos APA 7 (Niveles 1 a 5 en `Times New Roman`, `12 PT`) y párrafos con interlineado doble (`lineSpacing: 200`), alineación izquierda (`START`) y sangría de primera línea de `1,27 cm` (`indentFirstLine: 36 PT`).
   - Cuando se requieran cuadros de datos, activar `generar-tablas`.
   - Cuando se soliciten visualizaciones cuantitativas, activar `generar-graficas`.
   - Gestionar citas narrativas/parentéticas y la sección final **Referencias** (con sangría francesa `indentStart: 36 PT`, `indentFirstLine: 0 PT`) mediante `referencias-bibliograficas`.
7. **Verificar el resultado:**
   - Ejecutar el protocolo de `verificar-documentos` invocando `googleDocs` → `read_doc` y reportar el identificador (`documentId`) junto con el enlace directo del documento.

## Restricciones

- No utilizar comandos de terminal (`gdrive`, `gdocs`, `gwscli`), scripts Python/Node.js ni automatización del navegador.
- No inventar datos institucionales o personales vacíos en `estudiante.json` o `universidad.json`.
- Calcular siempre índices de `update_doc` en unidades de código UTF-16 y respetar que el cuerpo comienza en `index: 1`.
- Distinguir con claridad las reglas APA 7 de las preferencias institucionales (como el uso de hoja A4) y de las operaciones no soportadas por la API REST (como la inserción de campo dinámico `PAGE_NUMBER`).

## Criterios de validación

- El archivo creado en Google Drive tiene `mimeType: "application/vnd.google-apps.document"`.
- `read_doc` confirma tamaño A4 (`595.28 × 841.89 PT`), márgenes de `72 PT`, fuente `Times New Roman` `12 PT` e interlineado `200`.
- La portada está separada del cuerpo por un salto de página cuando `portada.pagina_independiente` es `true`.
- Todos los rangos de estilo coinciden con sus párrafos y títulos sin desbordes ni estilos filtrados.
- Se entrega el `documentId`, el enlace clicable y el resumen de elementos verificados y pendientes.
