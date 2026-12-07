# Plantilla Académica: Informe Universitario

> **Flexibilidad docente:** Esta estructura define el estándar del proyecto para informes técnicos, de laboratorio o de investigación documental. Si la guía del docente agrega, fusiona u omite apartados (por ejemplo, añadiendo *Materiales y equipos* o *Recomendaciones*), adapta los encabezados respetando la jerarquía APA 7 definida en `configuracion/formato.json`.

---

## Estructura del documento

### 1. Portada *(Página 1 — independiente)*
- Generada según `plantillas/portada.md` y la Skill `generar-portadas`.
- Seguida de salto de página (`insertPageBreak`).

### 2. Introducción *(Nivel 1: Centrado, Negrita)*
- Contextualización del tema y relevancia académica o práctica.
- Delimitación del alcance del informe y breve descripción de su organización.
- Párrafos con sangría de primera línea (`1,27 cm`) e interlineado doble (`2.0`).

### 3. Objetivos *(Nivel 1: Centrado, Negrita)*
- **Objetivo General** *(Nivel 2: Izquierda, Negrita)*: Propósito central expresado con verbo en infinitivo, objeto, método/medio y finalidad.
- **Objetivos Específicos** *(Nivel 2: Izquierda, Negrita)*: De 3 a 4 metas concretas y medibles ordenadas lógicamente (lista con viñetas o numerada nativa en Google Docs).

### 4. Marco Teórico *(Nivel 1: Centrado, Negrita)*
- Fundamentos conceptuales, definiciones clave, modelos o estándares pertinentes sustentados mediante citaciones narrativas y parentéticas verificables en APA 7.
- Subsecciones organizadas en **Nivel 2** y **Nivel 3** cuando la extensión lo amerite.

### 5. Desarrollo *(Nivel 1: Centrado, Negrita)*
- Exposición detallada del procedimiento, arquitectura, caso de estudio, análisis técnico o aplicación temática.
- Integración estructurada de evidencias y tablas comparativas nativas (`generar-tablas`) cuando aporten claridad.

### 6. Resultados o Análisis *(Nivel 1: Centrado, Negrita)*
- Interpretación crítica de los hallazgos, comparaciones o métricas evaluadas.
- Inclusión de tablas de síntesis (`Tabla N`) y gestión transparente de figuras/gráficas (`Figura N`) mediante `generar-graficas` (identificando explícitamente cualquier dato simulado si el estudiante pidió valores de ejemplo).

### 7. Conclusiones *(Nivel 1: Centrado, Negrita)*
- Síntesis directa de los hallazgos en correspondencia uno a uno con el objetivo general y los objetivos específicos planteados.
- Sin incorporar bibliografía ni datos nuevos no abordados en el desarrollo.

### 8. Referencias *(Nivel 1: Centrado, Negrita — en página nueva)*
- Lista alfabética de todas las fuentes citadas en el texto, con sangría francesa de `1,27 cm` (`indentStart: 36 PT`, `indentFirstLine: 0 PT`), verificadas conforme a `referencias-bibliograficas`.

### 9. Anexos *(Nivel 1: Centrado, Negrita — opcional, en página nueva)*
- Se incluye únicamente cuando el estudiante aporta o solicita material complementario (instrumentos, código fuente extenso, tablas auxiliares o glosario).
