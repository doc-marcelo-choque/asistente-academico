---
trigger: always_on
description: Normas de presentación académica basadas en APA 7ª edición (en español) e integración con preferencias institucionales.
---

# Regla: Formato Académico (APA 7 e Institucional)

Antes de estructurar o dar formato a cualquier documento académico, el agente debe leer `configuracion/estudiante.json`, `configuracion/universidad.json` y `configuracion/formato.json`.

## 1. Distinción entre APA 7 y preferencias institucionales

- **Norma base:** APA 7ª edición adaptada al español (`configuracion/formato.json`).
- **Preferencias institucionales del proyecto:**
  - **Tamaño de página A4** (`595.28 × 841.89 pt` / `21,0 × 29,7 cm`): constituye una configuración institucional definida en `configuracion/formato.json` (a diferencia del tamaño Carta habitual en EE. UU.).
  - **Portada universitaria:** incorpora datos institucionales (universidad, facultad, carrera, materia, docente, estudiante, gestión/fecha y ciudad/país) cuando así lo exija la universidad o el docente, diferenciándose de la portada estudiantil mínima de APA 7.
- Si las instrucciones específicas del docente difieren en algún parámetro (interlineado 1.5, alineación justificada, etc.), prevalece la instrucción explícita del docente para ese documento sin alterar permanentemente `configuracion/formato.json`.

## 2. Configuración de página y márgenes

- **Tamaño A4:** ancho `595.28 PT`, alto `841.89 PT` en `updateDocumentStyle.documentStyle.pageSize`.
- **Márgenes uniformes:** `2,54 cm` (`72 PT`) en `marginTop`, `marginBottom`, `marginLeft` y `marginRight`.

## 3. Tipografía, párrafos e interlineado

- **Fuente:** `Times New Roman` de `12 PT` en todo el documento (incluida la portada, los títulos y las referencias), salvo indicación distinta en `configuracion/formato.json`.
- **Interlineado:** Doble (`2.0` → `lineSpacing: 200` en Google Docs API), con `spaceAbove: 0 PT` y `spaceBelow: 0 PT`. En el interior de tablas extensas se admite interlineado `1.0` (`100`) o `1.5` (`150`) para mejorar la legibilidad conforme a APA 7.
- **Alineación:** Izquierda (`alignment: "START"`), dejando el margen derecho irregular (no justificar salvo pedido expreso del usuario).
- **Sangría de primera línea:** `1,27 cm` (`36 PT` en `indentFirstLine`) en la primera línea de cada párrafo de prosa del cuerpo. **Excepciones sin sangría de primera línea:** portada, título del resumen y texto del resumen (*Abstract*), títulos de niveles 1 a 3, números y títulos de tablas/figuras, y lista de referencias (que lleva sangría francesa).

## 4. Portada institucional

- Debe ubicarse en una **página independiente** (`insertPageBreak` al finalizar la portada cuando `portada.pagina_independiente` sea `true`).
- Si `universidad.json` contiene un `plantilla_google_docs_id` válido, copiar la plantilla con `googleDrive` → `copy_file` y reemplazar los marcadores con `googleDocs` → `update_doc`.
- Si `plantilla_google_docs_id` está vacío, construir la portada nativamente centrada, respetando los datos existentes en `estudiante.json` y `universidad.json` sin inventar campos vacíos.

## 5. Jerarquía de títulos APA 7 (todos en Times New Roman 12 pt)

- **Nivel 1:** Centrado, **Negrita**, Cada Palabra Iniciando en Mayúscula. El texto comienza en un nuevo párrafo con sangría.
- **Nivel 2:** Alineado a la izquierda (`START`), **Negrita**, Cada Palabra Iniciando en Mayúscula. El texto comienza en un nuevo párrafo con sangría.
- **Nivel 3:** Alineado a la izquierda (`START`), ***Negrita Cursiva***, Cada Palabra Iniciando en Mayúscula. El texto comienza en un nuevo párrafo con sangría.
- **Nivel 4:** Con sangría de `1,27 cm` (`36 PT`), **Negrita**, terminado en punto (`.`). El texto continúa en la misma línea.
- **Nivel 5:** Con sangría de `1,27 cm` (`36 PT`), ***Negrita Cursiva***, terminado en punto (`.`). El texto continúa en la misma línea.

## 6. Numeración de páginas

- APA 7 ubica el número de página en la esquina superior derecha del encabezado desde la página 1.
- **Nota técnica MCP:** `googleDocs` → `update_doc` permite crear encabezados (`createHeader`), pero la API REST de Google Docs no incluye una operación nativa para insertar el campo dinámico autonumérico `PAGE_NUMBER`. Si no se parte de una plantilla con numeración preconfigurada (`plantilla_google_docs_id`), el agente debe informar con precisión que la numeración automática queda pendiente para inserción manual en 1 clic desde Google Docs (`Insertar > Números de página`).

## 7. Tablas y figuras

- **Tablas:** Etiqueta en negrita (`Tabla 1`) alineada a la izquierda sin punto final; en la línea siguiente, título descriptivo en *cursiva*; tabla nativa de Google Docs (`insertTable`); al pie, `Nota.` en *cursiva* seguida del texto explicativo y fuente cuando corresponda. En estilo APA 7 puro solo se trazan bordes horizontales superiores/inferiores del encabezado y cierre inferior de la tabla (ocultando bordes verticales con ancho `0 PT`).
- **Figuras:** Etiqueta en negrita (`Figura 1`), título descriptivo en *cursiva* en la línea siguiente, imagen/gráfica centrada cuando exista soporte real, y `Nota.` al pie.

## 8. Citaciones en el texto y referencias bibliográficas

- **Citaciones:** Narrativas — Apellido (2023) — y parentéticas — (Apellido, 2023) o (Apellido, 2023, p. 45) en citas directas. Tres o más autores se abrevian con *et al.* desde la primera mención: (Apellido et al., 2024).
- **Sección de Referencias:** Inicia en página nueva (`insertPageBreak`), con el título **Referencias** (Nivel 1: centrado y en negrita), entradas ordenadas alfabéticamente por el apellido del primer autor y **sangría francesa de 1,27 cm** (`indentStart: 36 PT`, `indentFirstLine: 0 PT`).
