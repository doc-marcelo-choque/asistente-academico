---
name: referencias-bibliograficas
description: >-
  Gestiona citaciones en el texto (narrativas y parentéticas) y construye la
  lista de referencias bibliográficas verificables en formato APA 7ª edición
  (artículos científicos, libros, documentación técnica, páginas institucionales
  y DOI) con orden alfabético y sangría francesa en Google Docs.
---

# Skill: Gestión de Citaciones y Referencias Bibliográficas (APA 7)

## Descripción

Asegura que todo sustento teórico o técnico citado dentro de un documento académico cumpla rigurosamente con la 7ª edición de las normas APA (en español), verificando la existencia real de las fuentes antes de incorporarlas y aplicando formato nativo de sangría francesa en Google Docs.

## Condiciones de activación

- Al redactar cualquier documento académico que requiera sustento teórico, estado del arte, marco conceptual o discusión (informes, ensayos, monografías).
- Cuando el usuario solicita formatear, verificar, ordenar o agregar citas y referencias bibliográficas a un documento.

## Procedimiento de ejecución

1. **Recopilar y verificar las fuentes bibliográficas:**
   - Revisar primero las fuentes proporcionadas directamente por el usuario.
   - Si se requieren fuentes complementarias y existen herramientas autorizadas de búsqueda web o consulta documental en la sesión, **verificar siempre** autor(es), año, título exacto, revista o editorial, volumen/número, páginas y enlace **DOI** (`https://doi.org/...`) o URL oficial.
   - Si no es posible comprobar fehacientemente una referencia: solicitar las fuentes al usuario o marcar la entrada de manera explícita con `[PENDIENTE DE VERIFICACIÓN BIBLIOGRÁFICA]`.
2. **Redactar citaciones en el cuerpo del texto (APA 7):**
   - **Citación narrativa** (énfasis en el autor): `Apellido (2022)` o `Apellido y Apellido (2021)` o `Apellido et al. (2023)` (para tres o más autores desde la primera cita).
   - **Citación parentética** (énfasis en la idea): `(Apellido, 2022)`, `(Apellido & Apellido, 2021)` / `(Apellido y Apellido, 2021)` — manteniendo consistencia en español con `y` — o `(Apellido et al., 2023)`.
   - **Citas textuales:**
     - Menos de 40 palabras: integradas entre comillas dobles `“...”` indicando página `(Apellido, 2020, p. 34)` o párrafo `(párr. 4)`.
     - 40 palabras o más (cita en bloque): en párrafo aparte sin comillas, con sangría izquierda de bloque completo de `1,27 cm` (`indentStart: 36 PT`, `indentFirstLine: 0 PT`) e interlineado doble.
3. **Estructurar entradas según tipo documental en español:**
   - **Artículo científico con DOI:**
     `Apellido, N., y Apellido, M. (Año). Título del artículo en oración normal. Nombre de la Revista en Cursiva, volumen(número), pp–pp. https://doi.org/xxxx`
   - **Libro completo:**
     `Apellido, N. (Año). Título del libro en cursiva (N.ª ed.). Editorial. https://doi.org/xxxx` (si posee DOI).
   - **Documentación técnica o estándar oficial:**
     `Organización o Autor Corporativo. (Año). Título de la documentación o especificación técnica en cursiva (Versión X.Y). URL`
   - **Página o informe institucional:**
     `Nombre Completo de la Institución. (Año, día de mes o Año). Título del documento o página en cursiva. URL`
4. **Ordenar y aplicar formato en Google Docs (`googleDocs` → `update_doc`):**
   - Iniciar la sección en página nueva (`insertPageBreak`) con el encabezado de Nivel 1 **Referencias** (centrado, negrita, `Times New Roman` `12 PT`).
   - Ordenar todas las entradas en **estricto orden alfabético** por el apellido del primer autor (o nombre de la institución autora).
   - Aplicar a cada entrada de referencia **sangría francesa de 1,27 cm**:
     - En Google Docs API (`updateParagraphStyle`), configurar `indentStart: { magnitude: 36, unit: "PT" }` e `indentFirstLine: { magnitude: 0, unit: "PT" }`, con `lineSpacing: 200` y `alignment: "START"`.
     - *(Nota técnica: en la API de Google Docs, `indentStart` desplaza las líneas subsiguientes del párrafo mientras `indentFirstLine: 0` mantiene la primera línea en el margen izquierdo, produciendo la sangría colgante/francesa exacta de `1,27 cm`).*
   - Aplicar *cursiva* (`italic: true`) selectivamente al título del libro/informe o al nombre y volumen de la revista según corresponda.
5. **Validar correspondencia cita-referencia:**
   - Comprobar mediante `googleDocs` → `read_doc` que cada cita en el cuerpo exista en **Referencias** y viceversa.

## Restricciones

- **Tolerancia cero a referencias alucinadas:** prohibido inventar DOIs, autores, años, volúmenes, números de página o URLs inexistentes.
- No incluir en la sección **Referencias** obras que no hayan sido citadas en el cuerpo del documento.

## Criterios de validación

- Correspondencia 1 a 1 verificada entre citaciones del texto y entradas de **Referencias**.
- Orden alfabético correcto y sangría francesa (`indentStart: 36 PT`, `indentFirstLine: 0 PT`) verificada en `read_doc`.
- Títulos de revistas/libros correctamente formateados en cursiva y DOIs expresados como enlaces `https://doi.org/...` reales o marcados explícitamente como pendientes de verificación.
