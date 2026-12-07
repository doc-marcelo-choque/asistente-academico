---
name: generar-tablas
description: >-
  Diseña e inserta tablas nativas y editables en Google Docs con numeración,
  título descriptivo, encabezados, formato académico APA 7, notas al pie y
  validación dimensional mediante googleDocs MCP. Úsala siempre que un documento
  requiera cuadros comparativos, matrices de variables o tablas de resultados.
---

# Skill: Generar Tablas Académicas Nativas

## Descripción

Crea y formatea tablas nativas editables directamente en Google Docs utilizando `insertTable` y las operaciones de estilo de tabla de `googleDocs` → `update_doc`, cumpliendo con la estructura formal académica (número de tabla, título en cursiva, encabezados destacados, cuerpo estructurado y nota/fuente al pie).

## Condiciones de activación

- El usuario solicita incluir una tabla comparativa, cuadro resumen, matriz metodológica o tabla de datos en un documento de Google Docs.
- Un workflow académico (`generar-informe`, `generar-monografia`) requiere presentar información tabular estructurada.

## Procedimiento de ejecución

1. **Validar dimensiones y datos antes de insertar:**
   - Verificar que todas las filas tengan exactamente el mismo número de columnas (`columns >= 2`, `rows >= 2` incluyendo fila de encabezados).
   - Si los datos son ilustrativos o simulados a petición del usuario, preparar una nota explícita que lo declare conforme a `integridad-academica.md`.
2. **Inspeccionar el punto de inserción (`googleDocs` → `read_doc`):**
   - Leer el documento actual para obtener el índice exacto (`index`) donde se insertará el bloque de la tabla sin alterar el contenido previo.
3. **Insertar rótulo superior y título descriptivo:**
   - Línea 1: **`Tabla N`** (p. ej., `Tabla 1`) alineado a la izquierda (`START`), en **negrita** (`bold: true`), sin punto final, interlineado doble (`200`), `indentFirstLine: 0 PT`.
   - Línea 2: *Título Descriptivo y Conciso de la Tabla* alineado a la izquierda (`START`), en *cursiva* (`italic: true`, `bold: false`), interlineado doble (`200`), `indentFirstLine: 0 PT`.
4. **Insertar y poblar la tabla nativa (`insertTable` + `insertText`):**
   - Ejecutar `insertTable` con `rows` y `columns` exactos.
   - Poblar las celdas mediante operaciones `insertText` ordenadas estrictamente **desde la última celda (índice mayor) hasta la primera celda (índice menor)** — recordando que una tabla vacía insertada en `T` inicia en `T + 1`, cada fila suma 1 unidad de índice y cada celda vacía ocupa 2 unidades (`inicio_celda`, `párrafo_\n`).
5. **Aplicar formato académico a la tabla:**
   - Tipografía de celdas: `Times New Roman`, `12 PT` (o `10–11 PT` si la densidad de columnas lo exige para no truncar palabras), interlineado `100` o `150` dentro de celdas.
   - Encabezados (fila `0`): **negrita** (`bold: true`), fijación de fila de encabezado (`pinTableHeaderRows` con `pinnedHeaderRowsCount: 1`).
   - Bordes y sombreado:
     - **Estilo APA 7 clásico (por defecto):** bordes verticales invisibles (`width: 0 PT`, color blanco/transparente) y bordes horizontales de `0.75–1 PT` únicamente en la parte superior del encabezado, inferior del encabezado e inferior de la última fila.
     - **Estilo con cuadrícula o sombreado (cuando el usuario o docente lo solicite):** aplicar `backgroundColor` gris claro (p. ej., `rgbColor: {red: 0.92, green: 0.92, blue: 0.92}`) en la fila `0` y bordes uniformes de `0.75 PT`.
   - Anchos de columna proporcionales al ancho útil de página A4 (`451.28 PT` con márgenes de `72 PT`) mediante `updateTableColumnProperties` (`FIXED_WIDTH`).
   - Protección de paginación: aplicar `updateTableRowStyle` con `preventOverflow: true` para evitar que una fila se divida a mitad de oración entre dos páginas.
6. **Agregar nota y fuente al pie (cuando corresponda):**
   - Debajo de la tabla, insertar un párrafo sin sangría (`indentFirstLine: 0 PT`): `*Nota.* ` (con la palabra *Nota.* en cursiva seguida de punto) explicando abreviaturas, unidades, atribución de fuente verificada o indicación de datos simulados.
7. **Verificar tabla con `googleDocs` → `read_doc`:**
   - Comprobar que `rows` y `columns` coincidan, que ninguna celda haya quedado desplazada, que solo la fila `0` conserve negrita de encabezado y que todo el contenido previo permanezca intacto.

## Restricciones

- **Prohibido** dibujar tablas con caracteres ASCII (`|---|---|`, `+---+`) o insertar capturas de imagen cuando los datos pueden representarse como tabla nativa editable.
- No aplicar `bold: true` por accidente a las filas de datos al estilizar los encabezados.

## Criterios de validación

- `read_doc` muestra un elemento estructural `table` con el número exacto de filas y columnas esperado.
- Incluye número correlativo (`Tabla N`), título descriptivo en cursiva, encabezados en negrita y nota/fuente cuando aplica.
- Ningún texto de celda aparece truncado o mezclado en la celda adyacente.
