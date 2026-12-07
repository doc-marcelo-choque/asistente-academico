# Plantilla Académica: Monografía Universitaria

> **Flexibilidad docente:** Esta plantilla cubre tanto monografías de compilación bibliográfica como monografías de análisis o investigación aplicada. La sección *Metodología* y los *Anexos* se incluyen cuando correspondan a la naturaleza del estudio o a la rúbrica de la asignatura/diplomado.

---

## Estructura del documento

### 1. Portada *(Página 1 — independiente)*
- Generada mediante `plantillas/portada.md` y la Skill `generar-portadas`, cerrada con salto de página (`insertPageBreak`).

### 2. Resumen *(Página 2 — Nivel 1: Centrado, Negrita)*
- Párrafo único sin sangría de primera línea (`indentFirstLine: 0 PT`), entre 150 y 250 palabras, que sintetiza problema, objetivo general, enfoque/alcance, hallazgos principales y conclusión central.
- Línea inmediata con sangría de `1,27 cm`: ***Palabras clave:*** 3 a 5 términos en minúsculas separados por comas.
- Salto de página (`insertPageBreak`).

### 3. Índice *(Página 3 — Nivel 1: Centrado, Negrita)*
- Relación jerárquica de los capítulos, subcapítulos, lista de tablas/figuras (si aplica), referencias y anexos.
- *(Nota MCP: se estructura jerárquicamente el esquema completo e informa al estudiante cómo actualizar números dinámicos en Google Docs con `Insertar > Índice` si desea paginación automática vinculada).*
- Salto de página (`insertPageBreak`).

### 4. Introducción *(Nivel 1: Centrado, Negrita)*
- Presentación general de la temática, relevancia disciplinar, contexto actual y descripción de los capítulos que componen la monografía.

### 5. Planteamiento del Problema *(Nivel 1: Centrado, Negrita)*
- **Descripción de la situación problemática** *(Nivel 2)*: Antecedentes, causas y consecuencias observadas en la literatura.
- **Formulación del problema** *(Nivel 2)*: Pregunta central de investigación clara y delimitada.
- **Justificación y alcance** *(Nivel 2)*: Relevancia teórica, práctica o social y delimitación temática/espacial/temporal.

### 6. Objetivos *(Nivel 1: Centrado, Negrita)*
- **Objetivo General** *(Nivel 2)*: Enunciado integral alineado directamente con la pregunta de investigación.
- **Objetivos Específicos** *(Nivel 2)*: Secuencia metodológica de objetivos derivados que estructuran los capítulos de desarrollo.

### 7. Marco Teórico *(Nivel 1: Centrado, Negrita)*
- Estado del arte y bases conceptuales organizadas en subcapítulos temáticos (**Nivel 2** y **Nivel 3**).
- Integración rigurosa de citaciones narrativas y parentéticas verificables en APA 7 (libros, artículos con DOI, estándares técnicos e informes institucionales).

### 8. Metodología *(Nivel 1: Centrado, Negrita — cuando corresponda)*
- Enfoque, tipo y diseño de investigación (p. ej., revisión documental sistemática, estudio descriptivo, comparativo o aplicado).
- Criterios de selección de fuentes, técnicas/instrumentos de análisis y matriz metodológica opcional (`generar-tablas`).

### 9. Desarrollo *(Nivel 1: Centrado, Negrita)*
- Desarrollo analítico profundo de los ejes definidos en los objetivos específicos.
- Incorporación de tablas comparativas o de síntesis (`generar-tablas`) y figuras/gráficas cuando exista soporte y datos verificables (`generar-graficas`).

### 10. Discusión *(Nivel 1: Centrado, Negrita)*
- Contrastación crítica de los hallazgos desarrollados frente a los autores del marco teórico, alcances logrados y limitaciones identificadas.

### 11. Conclusiones *(Nivel 1: Centrado, Negrita)*
- Respuesta directa a la pregunta de investigación y balance de cumplimiento de cada objetivo específico, más recomendaciones académicas o técnicas si la cátedra las solicita.

### 12. Referencias *(Nivel 1: Centrado, Negrita — en página nueva)*
- Bibliografía completa citada en el documento, ordenada alfabéticamente y con sangría francesa de `1,27 cm` (`indentStart: 36 PT`, `indentFirstLine: 0 PT`).

### 13. Anexos *(Nivel 1: Centrado, Negrita — en página nueva, cuando corresponda)*
- Fichas bibliográficas, cuadros extendidos, instrumentos o material suplementario numerado (`Anexo A`, `Anexo B`).
