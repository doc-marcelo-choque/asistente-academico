---
name: generar-portadas
description: >-
  Construye portadas universitarias e institucionales en Google Docs combinando
  los datos permanentes de estudiante.json y universidad.json con los datos
  variables del trabajo académico. Úsala al iniciar cualquier informe, ensayo o
  monografía, o cuando el usuario solicite agregar una carátula o portada.
---

# Skill: Generar Portadas Académicas

## Descripción

Recupera los datos permanentes del estudiante y de la universidad desde `configuracion/` y construye la portada académica en la primera página del documento en Google Docs (ya sea a partir de una plantilla institucional en Drive o mediante composición nativa en `googleDocs` MCP), solicitando al usuario únicamente los campos variables ausentes.

## Condiciones de activación

- Al generar un documento académico cuando `portada.habilitada` es `true` en `configuracion/formato.json`.
- Cuando el usuario solicita crear o actualizar la portada/carátula de un documento en Google Docs.

## Procedimiento de ejecución

1. **Leer configuraciones permanentes:**
   - Leer `configuracion/estudiante.json`, `configuracion/universidad.json`, `configuracion/formato.json` y `plantillas/portada.md`.
2. **Evaluar datos disponibles y solicitar solo los variables faltantes:**
   - No volver a pedir ningún dato que ya tenga valor no vacío en `estudiante.json` o `universidad.json` (por ejemplo, `nombre_completo`, `ciudad`, `pais`).
   - Revisar si el usuario ya proporcionó los datos variables del trabajo; solicitar **únicamente** los que falten entre:
     - **Materia / Asignatura**
     - **Título del trabajo**
     - **Docente**
     - **Fecha de presentación**
     - **Gestión académica** (p. ej., `I-2026` o `II-2026`)
     - **Tipo de trabajo** (Informe académico, Ensayo, Monografía, etc.)
   - Si algún campo opcional de `estudiante.json` o `universidad.json` está vacío (como `sigla`, `sede` o `semestre`) y el usuario no lo indicó, omitir esa línea limpia o consultar de forma agrupada si desea incluir el nombre de la universidad/carrera en la portada, **sin inventar jamás valores**.
3. **Seleccionar modalidad de construcción:**
   - **Modalidad A — Con plantilla institucional (`plantilla_google_docs_id` definido):**
     1. Copiar el documento base mediante `googleDrive` → `copy_file` (`fileId: plantilla_google_docs_id`, `title`).
     2. Inspeccionar marcadores con `googleDocs` → `read_doc`.
     3. Sustituir marcadores (`{{TITULO}}`, `{{ESTUDIANTE}}`, `{{MATERIA}}`, `{{DOCENTE}}`, `{{FECHA}}`, etc.) usando `replaceAllText` en `googleDocs` → `update_doc`.
   - **Modalidad B — Construcción nativa en Google Docs (`plantilla_google_docs_id` vacío):**
     1. Si `logo_url` en `universidad.json` contiene una URL pública accesible (`<= 2 kB`), insertar el escudo centrado al inicio con `insertInlineImage`; si está vacío, omitir sin error.
     2. Insertar el bloque institucional superior (universidad, facultad, carrera si están disponibles), el tipo de trabajo y el **Título del trabajo** en **negrita**, centrado (`alignment: "CENTER"`), seguido de los metadatos del autor (`nombre_completo`), materia, docente, gestión académica y bloque inferior con `ciudad`, `pais` y `fecha de presentación`.
     3. Aplicar fuente `Times New Roman` `12 PT`, interlineado doble (`lineSpacing: 200`) y alineación centrada (`CENTER`) en toda la portada.
     4. Si `portada.pagina_independiente` es `true`, insertar un salto de página (`insertPageBreak`) inmediatamente al final de la portada para que el contenido inicie en la página 2.
4. **Verificar la portada:**
   - Invocar `googleDocs` → `read_doc` para confirmar que no quedaron marcadores `{{...}}` sin reemplazar, que todos los párrafos de la portada están centrados y que el salto de página separa correctamente el cuerpo.

## Restricciones

- **Prohibido volver a pedir** datos que ya existan con valor en `configuracion/estudiante.json` o `configuracion/universidad.json`.
- **Prohibido inventar** nombres de universidades, facultades, carreras, docentes, semestres o siglas.
- No utilizar URLs privadas de Drive en `insertInlineImage` ni cambiar permisos de archivos a públicos sin instrucción explícita del usuario.

## Criterios de validación

- Todos los datos permanentes no vacíos de `estudiante.json` y `universidad.json` aparecen reflejados con exactitud.
- No aparece ningún dato inventado ni marcador residual sin sustituir.
- La portada emplea `Times New Roman` `12 PT`, alineación `CENTER`, interlineado `200` y finaliza con salto de página independiente cuando corresponde.
