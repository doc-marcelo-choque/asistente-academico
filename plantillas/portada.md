# Plantilla: Portada Académica Institucional

> **Regla de adaptación:** Esta plantilla combina los datos permanentes de `configuracion/estudiante.json` y `configuracion/universidad.json` con los datos variables de cada entrega. Si un campo opcional de los JSON está vacío (por ejemplo, `sigla`, `facultad`, `sede` o `semestre`) y el estudiante no lo especificó, **se omite la línea sin dejar marcadores visibles ni inventar información**. Si el docente exige la portada estudiantil simplificada de APA 7, puede adaptarse reduciéndola a título, autor, afiliación, asignatura, docente y fecha.

---

## Disposición visual en Google Docs (Centrada, Times New Roman 12 pt, Interlineado 2.0)

```text
[LOGO INSTITUCIONAL — solo si logo_url es una URI pública accesible]

{{UNIVERSIDAD_NOMBRE}} ({{UNIVERSIDAD_SIGLA}})
{{FACULTAD}}
{{CARRERA}}
{{SEDE}}


{{TIPO_DE_TRABAJO}}

{{TITULO_DEL_TRABAJO_EN_NEGRITA}}


Estudiante: {{ESTUDIANTE_NOMBRE_COMPLETO}}
Semestre: {{ESTUDIANTE_SEMESTRE}}
Materia: {{MATERIA}}
Docente: {{DOCENTE}}
Gestión académica: {{GESTION_ACADEMICA}}


{{CIUDAD}}, {{PAIS}}
{{FECHA_DE_PRESENTACION}}
```

---

## Mapeo de variables

| Marcador | Origen | Obligatoriedad |
| :--- | :--- | :--- |
| `{{UNIVERSIDAD_NOMBRE}}` | `configuracion/universidad.json` → `nombre` | Opcional si está vacío (no inventar) |
| `{{UNIVERSIDAD_SIGLA}}` | `configuracion/universidad.json` → `sigla` | Opcional si está vacío |
| `{{FACULTAD}}` | `universidad.json` o `estudiante.json` → `facultad` | Opcional si está vacío |
| `{{CARRERA}}` | `estudiante.json` o `universidad.json` → `carrera` | Opcional si está vacío |
| `{{SEDE}}` | `configuracion/universidad.json` → `sede` | Opcional si está vacío |
| `{{TIPO_DE_TRABAJO}}` | Dato variable de la solicitud | Requerido (p. ej. *Informe Académico*) |
| `{{TITULO_DEL_TRABAJO_EN_NEGRITA}}` | Dato variable de la solicitud | Requerido (centrado y en **negrita**) |
| `{{ESTUDIANTE_NOMBRE_COMPLETO}}` | `configuracion/estudiante.json` → `nombre_completo` | Permanente |
| `{{ESTUDIANTE_SEMESTRE}}` | `configuracion/estudiante.json` → `semestre` | Opcional si está vacío |
| `{{MATERIA}}` | Dato variable de la solicitud | Requerido |
| `{{DOCENTE}}` | Dato variable de la solicitud | Requerido |
| `{{GESTION_ACADEMICA}}` | Dato variable de la solicitud | Requerido o inferible solo si el usuario la indica |
| `{{CIUDAD}}`, `{{PAIS}}` | `estudiante.json` / `universidad.json` | Permanente (`La Paz, Bolivia`) |
| `{{FECHA_DE_PRESENTACION}}` | Dato variable de la solicitud | Requerido |

## Cierre de portada

- Si `portada.pagina_independiente` es `true` en `configuracion/formato.json`, insertar siempre un **salto de página (`insertPageBreak`)** al final de `{{FECHA_DE_PRESENTACION}}`.
