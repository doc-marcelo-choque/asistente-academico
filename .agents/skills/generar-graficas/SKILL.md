---
name: generar-graficas
description: >-
  Genera, valida e incorpora gráficas estadísticas y diagramas conceptuales
  en documentos académicos de Google Docs utilizando QuickChart, Chart.js,
  Graphviz y los servidores MCP oficiales de Google Docs y Google Drive.
  Aplica criterios de integridad científica, formato APA 7, seguridad,
  validación técnica y alternativas transparentes cuando la inserción
  automática no sea posible.
---

# Skill: Generar e Incorporar Gráficas Académicas

## 1. Descripción

Gestiona la creación e incorporación automatizada de gráficas estadísticas, visualizaciones cuantitativas y diagramas conceptuales en documentos académicos de Google Docs.

Utiliza QuickChart como proveedor principal para generar imágenes PNG mediante URI HTTPS, sin necesidad de instalar librerías de Python, configurar servicios adicionales de almacenamiento ni publicar archivos personales de Google Drive.

La creación y edición del documento se realiza exclusivamente mediante los servidores MCP oficiales `googleDocs` y `googleDrive`.

Todas las figuras deben respetar los criterios metodológicos, de presentación y citación establecidos por APA 7 y las configuraciones académicas del proyecto.

## 2. Condiciones de activación

Activar esta Skill cuando:

- El usuario solicite una gráfica estadística.
- El usuario solicite un histograma, gráfico de barras, líneas, dispersión o circular.
- El documento contenga datos cuantitativos que requieran representación visual.
- Un ensayo requiera evidencia estadística gráfica.
- Un informe presente resultados experimentales.
- Una investigación requiera comparar variables o distribuciones.
- El usuario solicite un diagrama conceptual.
- El usuario solicite un diagrama de flujo, arquitectura o proceso.
- Existan marcadores de figuras pendientes dentro de un documento.
- Un workflow académico solicite explícitamente la generación de figuras.

La Skill puede ejecutarse de forma independiente o como parte de los workflows de generación de documentos académicos.

## 3. Herramientas autorizadas

### 3.1. Google Docs MCP

Utilizar las herramientas disponibles para:

- Leer documentos mediante `read_doc`.
- Modificar documentos mediante `update_doc`.
- Insertar imágenes mediante `insertInlineImage`, cuando esté soportado.
- Reemplazar imágenes mediante `replaceImage`, cuando corresponda.
- Insertar etiquetas, títulos y notas.
- Aplicar formato académico.
- Verificar los objetos gráficos incorporados.

Inspeccionar siempre el esquema real de las herramientas disponibles antes de ejecutar operaciones.

### 3.2. Google Drive MCP

Utilizar para:

- Localizar documentos existentes.
- Recuperar identificadores de archivos.
- Consultar metadatos documentales.
- Identificar la carpeta académica correspondiente.

No modificar permisos de acceso sin autorización explícita.

### 3.3. QuickChart

Utilizar QuickChart como servicio auxiliar autorizado para generar imágenes a partir de configuraciones estructuradas.

Endpoint de gráficas estadísticas:

`https://quickchart.io/chart`

Endpoint de diagramas Graphviz:

`https://quickchart.io/graphviz`

Endpoint para generar URL cortas de gráficas:

`https://quickchart.io/chart/create`

QuickChart se utiliza exclusivamente para generar recursos gráficos, no para crear ni modificar documentos de Google Docs.

### 3.4. Tecnologías de representación

- Chart.js para gráficas estadísticas.
- Graphviz y lenguaje DOT para diagramas conceptuales y procesos.
- JSON para configuraciones estructuradas.
- URI HTTPS para la transferencia de recursos gráficos.

No es necesario instalar dependencias locales para el funcionamiento básico de esta Skill.

## 4. Tipos de visualizaciones soportadas

### 4.1. Gráficas estadísticas

- Gráficas de barras verticales.
- Gráficas de barras horizontales.
- Barras agrupadas.
- Barras apiladas.
- Gráficas de líneas.
- Gráficas de dispersión.
- Histogramas.
- Distribuciones de frecuencias.
- Gráficas circulares.
- Gráficas de dona.
- Gráficas radar.
- Gráficas de áreas.
- Gráficas de burbujas.
- Gráficas comparativas de múltiples series.
- Gráficas combinadas cuando exista soporte.

### 4.2. Diagramas conceptuales

- Diagramas de flujo.
- Diagramas de procesos.
- Mapas conceptuales.
- Diagramas jerárquicos.
- Organigramas.
- Arquitecturas de software.
- Arquitecturas de datos.
- Diagramas metodológicos.
- Modelos conceptuales de investigación.
- Diagramas de Machine Learning.
- Flujos de trabajo de inteligencia artificial.
- Diagramas de relaciones entre componentes.

## 5. Recuperar configuraciones del proyecto

Antes de generar una figura, consultar los archivos existentes que resulten pertinentes:

- `configuracion/formato.json`.
- `configuracion/universidad.json`.
- `configuracion/estudiante.json`.
- Plantilla documental correspondiente.
- Rules relacionadas con integridad académica.
- Rules relacionadas con seguridad.
- Skill de formato APA 7.
- Skill de referencias bibliográficas.
- Skill de verificación documental.

Utilizar las configuraciones existentes como fuente principal de parámetros.

No modificar automáticamente estos archivos durante la generación de figuras.

## 6. Validación de datos

### 6.1. Datos cuantitativos

Comprobar que exista información suficiente para construir la visualización:

- Nombre de las variables.
- Categorías.
- Valores numéricos.
- Unidades de medida.
- Periodo de observación.
- Población o muestra, cuando corresponda.
- Fuente de los datos.
- Contexto metodológico.
- Significado de los indicadores.

Verificar que los valores sean coherentes con las categorías y unidades declaradas.

### 6.2. Integridad científica

No inventar valores, porcentajes, resultados experimentales ni tamaños muestrales.

Cuando los datos provengan de una publicación científica:

- Identificar los autores.
- Identificar el año.
- Identificar la publicación.
- Verificar el significado del indicador.
- Comprobar la correspondencia entre los datos y la interpretación.
- Registrar el DOI o URL cuando esté disponible.

No atribuir a un artículo cifras que no hayan sido verificadas.

No presentar percepciones de encuestas como resultados experimentales.

No combinar datos de estudios incompatibles para construir tendencias artificiales.

### 6.3. Datos simulados

Cuando no existan datos reales, utilizar datos simulados únicamente si:

- El usuario los autoriza expresamente.
- La actividad tiene fines demostrativos.
- La figura identifica claramente su naturaleza simulada.
- La interpretación no presenta los datos como evidencia científica.

Incluir en la nota:

*Nota.* Datos simulados con fines ilustrativos. Elaboración propia.

### 6.4. Datos insuficientes

Si faltan datos indispensables:

1. Intentar recuperarlos de la información disponible.
2. Revisar las fuentes autorizadas.
3. Solicitar únicamente la información indispensable.
4. No generar la gráfica hasta disponer de información suficiente.
5. No impedir la generación de otras secciones documentales que no dependan de la figura.

## 7. Selección del tipo de gráfica

Seleccionar el tipo de visualización según la naturaleza de los datos.

| Tipo de gráfica | Aplicación recomendada |
|---|---|
| Barras | Comparación entre categorías |
| Barras horizontales | Categorías con etiquetas extensas |
| Barras agrupadas | Comparación entre varios grupos |
| Barras apiladas | Composición de categorías |
| Líneas | Evolución temporal |
| Dispersión | Relación entre variables cuantitativas |
| Histograma | Distribución de una variable continua |
| Distribución de frecuencias | Frecuencias absolutas o relativas |
| Circular | Proporciones de un total |
| Dona | Composición porcentual |
| Radar | Comparación multidimensional |
| Áreas | Evolución y magnitud acumulada |
| Burbujas | Relación entre tres variables |
| Diagrama conceptual | Relaciones entre conceptos |
| Diagrama de flujo | Secuencia de actividades |
| Diagrama de arquitectura | Componentes y conexiones de un sistema |

Aplicar adicionalmente los siguientes criterios:

- Utilizar gráficos circulares únicamente para categorías mutuamente excluyentes que representen un total.
- Comprobar que las proporciones sumen aproximadamente 100 %, considerando posibles redondeos.
- Utilizar histogramas con intervalos numéricos consistentes.
- Construir histogramas mediante frecuencias previamente calculadas cuando no exista un tipo nativo compatible.
- Evitar gráficas de líneas para categorías sin orden natural.
- No interpretar correlación como causalidad.
- Evitar representaciones tridimensionales que distorsionen los datos.
- Mantener escalas proporcionales y justificadas.

## 8. Generación de gráficas mediante QuickChart

### 8.1. Configuración general

Construir una configuración JSON compatible con Chart.js.

Utilizar preferentemente Chart.js versión 4, especificando explícitamente la versión en la solicitud de QuickChart.

Parámetros recomendados:

- `version=4`.
- `format=png`.
- `width=1000`.
- `height=600`.
- `devicePixelRatio=2`.
- `backgroundColor=white`.

Adaptar las dimensiones cuando la naturaleza de la gráfica lo requiera.

### 8.2. Estilo académico

Aplicar los siguientes criterios visuales:

- Fondo blanco.
- Colores sobrios y distinguibles.
- Contraste suficiente.
- Tipografía legible.
- Etiquetas de ejes completas.
- Unidades de medida visibles.
- Leyendas cuando existan múltiples series.
- Escalas coherentes.
- Ausencia de elementos decorativos innecesarios.
- Ausencia de efectos tridimensionales.
- Legibilidad al imprimir en escala de grises.

Utilizar colores consistentes entre las figuras de un mismo documento.

No depender exclusivamente del color para distinguir categorías importantes.

### 8.3. Configuración de ejemplo

El siguiente ejemplo utiliza datos simulados exclusivamente para demostrar la estructura técnica.

```json
{
  "type": "bar",
  "data": {
    "labels": ["Grupo A", "Grupo B", "Grupo C"],
    "datasets": [
      {
        "label": "Porcentaje",
        "data": [25, 45, 70],
        "backgroundColor": "#64748B",
        "borderColor": "#334155",
        "borderWidth": 1
      }
    ]
  },
  "options": {
    "responsive": false,
    "plugins": {
      "legend": {
        "display": false
      }
    },
    "scales": {
      "y": {
        "beginAtZero": true,
        "max": 100,
        "title": {
          "display": true,
          "text": "Porcentaje (%)"
        }
      },
      "x": {
        "title": {
          "display": true,
          "text": "Grupos"
        }
      }
    }
  }
}
```

No reutilizar los datos del ejemplo como resultados científicos reales.

### 8.4. Construcción de la URI

Construir la URI utilizando el siguiente patrón:

```text
https://quickchart.io/chart?version=4&format=png&width=1000&height=600&devicePixelRatio=2&backgroundColor=white&c=CONFIGURACION_CODIFICADA
```

Reemplazar `CONFIGURACION_CODIFICADA` por el JSON de Chart.js codificado mediante URL encoding.

Aplicar codificación porcentual UTF-8 a los valores de los parámetros.

No enviar caracteres especiales sin codificar.

No utilizar una URI que contenga espacios sin codificar, saltos de línea, credenciales o datos privados.

Utilizar JSON compacto para reducir la longitud de la URI.

### 8.5. Control de longitud de la URI

Google Docs establece una longitud máxima de 2 kB para la URI proporcionada a `insertInlineImage`.

Antes de insertar una gráfica:

1. Calcular o comprobar la longitud en bytes de la URI final.
2. Mantener preferentemente una longitud inferior a 2000 bytes.
3. Eliminar propiedades opcionales innecesarias.
4. Simplificar la configuración sin alterar los datos.
5. Utilizar una URL corta de QuickChart cuando resulte necesario y exista una herramienta HTTP autorizada.

No eliminar observaciones ni modificar valores estadísticos únicamente para reducir la longitud de la URI.

### 8.6. Generación de URL corta

Cuando la URI convencional supere el límite permitido, utilizar, si está disponible, una solicitud HTTP POST al endpoint:

```text
https://quickchart.io/chart/create
```

Ejemplo conceptual del cuerpo JSON:

```json
{
  "version": "4",
  "format": "png",
  "width": 1000,
  "height": 600,
  "devicePixelRatio": 2,
  "backgroundColor": "white",
  "chart": {
    "type": "bar",
    "data": {
      "labels": ["Grupo A", "Grupo B"],
      "datasets": [
        {
          "data": [25, 45]
        }
      ]
    }
  }
}
```

Comprobar que la respuesta indique éxito y contenga una URL HTTPS válida.

Utilizar la URL devuelta por el servicio, sin inventar identificadores ni direcciones.

Verificar que la URL continúe disponible antes de insertar la imagen.

No asumir que las URL cortas permanecen disponibles indefinidamente.

Si no existe una herramienta autorizada para realizar la solicitud POST, utilizar una configuración simplificada compatible con el límite de longitud o aplicar el procedimiento alternativo.

## 9. Generación de diagramas mediante Graphviz

### 9.1. Construcción conceptual

Identificar:

- Concepto central.
- Componentes.
- Entidades.
- Relaciones.
- Jerarquías.
- Dirección del flujo.
- Dependencias.
- Resultados esperados.

El diagrama debe ser coherente con el contenido académico del documento.

No incorporar relaciones causales no sustentadas.

### 9.2. Configuración DOT

Construir una representación utilizando el lenguaje DOT.

Ejemplo:

```dot
digraph ModeloConceptual {
    graph [
        rankdir=TB,
        bgcolor="white",
        dpi=150,
        nodesep=0.4,
        ranksep=0.6
    ];

    node [
        shape=box,
        style="rounded,filled",
        fillcolor="#EFF6FF",
        color="#475569",
        fontname="Arial",
        fontsize=12
    ];

    edge [
        color="#475569"
    ];

    IA [
        label="Integración responsable de IA"
    ];

    A [
        label="Alfabetización digital"
    ];

    B [
        label="Ética y privacidad"
    ];

    C [
        label="Supervisión humana"
    ];

    D [
        label="Evaluación académica"
    ];

    R [
        label="Desarrollo de competencias",
        fillcolor="#DCFCE7"
    ];

    IA -> A;
    IA -> B;
    IA -> C;
    IA -> D;

    A -> R;
    B -> R;
    C -> R;
    D -> R;
}
```

### 9.3. Construcción de la URI Graphviz

Utilizar el siguiente patrón:

```text
https://quickchart.io/graphviz?format=png&graph=DOT_CODIFICADO
```

Codificar correctamente la definición DOT mediante URL encoding.

Comprobar que la URI:

- Utilice HTTPS.
- Devuelva una imagen PNG.
- No supere los 2 kB permitidos por Google Docs.
- No contenga información privada.
- Sea accesible sin autenticación.

Si el diagrama resulta demasiado complejo:

- Reducir atributos visuales redundantes.
- Simplificar identificadores internos.
- Mantener todas las relaciones conceptuales relevantes.
- Dividir el diagrama en figuras independientes únicamente cuando resulte metodológicamente apropiado.
- Aplicar una alternativa si no puede construirse una URI compatible.

No utilizar el endpoint de URL cortas de Chart.js para diagramas DOT sin comprobar expresamente su compatibilidad.

## 10. Validación técnica de la imagen

Antes de ejecutar la inserción:

1. Comprobar que la URI tenga una estructura válida.
2. Comprobar que el dominio esté autorizado.
3. Verificar que utilice HTTPS.
4. Comprobar que no supere los 2 kB.
5. Comprobar que no contenga credenciales.
6. Realizar una solicitud HTTP GET, cuando exista una herramienta autorizada.
7. Verificar una respuesta HTTP exitosa.
8. Comprobar que el Content-Type corresponda a una imagen compatible.
9. Comprobar que el contenido no sea HTML ni una respuesta de error.
10. Verificar que el contenido visual corresponda a la gráfica solicitada cuando exista capacidad de inspección de imágenes.

Google Docs admite imágenes PNG, JPEG y GIF dentro de sus límites técnicos. Utilizar preferentemente PNG.

No insertar SVG, PDF, HTML ni contenido Base64 directamente mediante `insertInlineImage`.

Si no existe una herramienta HTTP o visual autorizada, clasificar la comprobación previa como no verificable y utilizar la respuesta de inserción y la lectura posterior del documento como evidencia técnica.

## 11. Comprobación de los servidores MCP

Antes de modificar el documento:

1. Inspeccionar las herramientas disponibles de `googleDocs`.
2. Confirmar la existencia de `read_doc`.
3. Confirmar la existencia de `update_doc`.
4. Inspeccionar el esquema de parámetros.
5. Comprobar si admite `insertInlineImage`.
6. Recuperar el identificador real del documento.
7. Leer la estructura documental.

No asumir que todas las operaciones disponibles en Google Docs REST API están necesariamente expuestas por Google Docs MCP.

Adaptar las solicitudes al esquema real de las herramientas.

Ante errores de autenticación o autorización, detener las operaciones MCP e informar del mensaje original.

No solicitar tokens OAuth mediante el chat.

No modificar credenciales ni configuraciones globales.

## 12. Formato APA 7 para figuras

Toda gráfica o diagrama debe incorporarse como figura académica.

### 12.1. Numeración

Utilizar numeración consecutiva:

**Figura 1**

**Figura 2**

**Figura 3**

Aplicar negrita al número de figura.

Utilizar alineación izquierda y eliminar la sangría de primera línea.

No reiniciar la numeración entre secciones del mismo documento.

### 12.2. Título

Insertar el título descriptivo en la línea siguiente.

Ejemplo:

*Comparación de indicadores de desempeño entre algoritmos de clasificación*

Aplicar cursiva y alineación izquierda.

El título debe ser breve, preciso y descriptivo.

### 12.3. Imagen

Insertar la gráfica debajo del título.

Centrar horizontalmente la imagen.

Utilizar un ancho acorde con el área útil de la página.

Como configuración predeterminada, utilizar aproximadamente entre 380 y 440 PT de ancho, siempre que el formato del documento lo permita.

Mantener las proporciones originales.

No deformar ni recortar información relevante.

### 12.4. Nota

Incorporar una nota cuando sea necesaria para explicar:

- Variables.
- Unidades.
- Abreviaturas.
- Fuentes.
- Metodología.
- Datos simulados.
- Adaptaciones de figuras existentes.

Ejemplos:

*Nota.* Elaboración propia a partir de datos de García et al. (2025).

*Nota.* Los valores representan frecuencias relativas expresadas en porcentajes.

*Nota.* Datos simulados con fines ilustrativos.

Cuando se reproduzca o adapte una figura de terceros, incorporar la atribución correspondiente y considerar las condiciones de copyright o licencia aplicables.

Aplicar cursiva únicamente a la etiqueta `Nota.` y mantener el resto del texto con formato normal, salvo otros elementos que requieran cursiva.

### 12.5. Referencia dentro del texto

Mencionar cada figura dentro del discurso académico.

Ejemplos:

- Como se observa en la Figura 1, existe una diferencia entre los grupos evaluados.
- La Figura 2 presenta el modelo conceptual propuesto.
- Los resultados de la Figura 3 muestran la evolución temporal del indicador.

No utilizar referencias ambiguas como «la gráfica de arriba» o «la siguiente imagen».

### 12.6. Elementos editables

El número de figura, título y nota deben permanecer como texto editable de Google Docs.

No incorporar estos elementos dentro del PNG.

La imagen debe contener únicamente la visualización, sus ejes, etiquetas, leyendas y componentes gráficos necesarios.

## 13. Inserción mediante Google Docs MCP

### 13.1. Localización del punto de inserción

Ejecutar `googleDocs` → `read_doc`.

Identificar:

- El cuerpo del documento.
- La pestaña correspondiente, cuando exista.
- Los índices estructurales.
- La numeración de figuras existentes.
- Los marcadores reservados.
- Los objetos gráficos ya incorporados.

Utilizar marcadores estructurados cuando resulte necesario:

```text
[[FIGURA_01]]
[[FIGURA_02]]
[[FIGURA_03]]
```

Preferir que cada marcador ocupe un párrafo independiente.

No utilizar índices calculados arbitrariamente.

Considerar que los índices de Google Docs se expresan en unidades UTF-16.

### 13.2. Preparar la solicitud

Construir una operación equivalente a:

```json
{
  "insertInlineImage": {
    "location": {
      "index": 1500
    },
    "uri": "URI_HTTPS_VALIDADA",
    "objectSize": {
      "width": {
        "magnitude": 420,
        "unit": "PT"
      }
    }
  }
}
```

El índice `1500` es exclusivamente ilustrativo.

Reemplazarlo por el índice obtenido mediante `read_doc`.

Utilizar el identificador de pestaña cuando sea necesario y esté soportado.

Al especificar únicamente el ancho, permitir que Google Docs conserve automáticamente la relación de aspecto.

### 13.3. Ejecutar la inserción

1. Confirmar el documento de destino.
2. Verificar que la figura no exista previamente.
3. Localizar el marcador o posición de inserción.
4. Ejecutar `update_doc` con `insertInlineImage`.
5. Comprobar la respuesta.
6. Leer nuevamente el documento.
7. Confirmar la existencia del objeto gráfico.
8. Eliminar únicamente el marcador correspondiente.
9. Aplicar alineación centrada al párrafo de la imagen.
10. Leer nuevamente el documento para comprobar el resultado final.

Recalcular los índices después de operaciones que modifiquen la estructura.

No utilizar índices antiguos para insertar figuras posteriores.

No eliminar marcadores si la inserción no ha sido confirmada.

### 13.4. Reemplazo de imágenes

Cuando una figura existente requiera correcciones:

- Recuperar el identificador del objeto gráfico.
- Utilizar `replaceImage` si está disponible.
- Generar una nueva URI validada.
- Mantener el número de figura, título y nota.
- Verificar nuevamente el documento.

Si `replaceImage` no está disponible, utilizar operaciones compatibles que eviten duplicar imágenes.

## 14. Integración con las demás Skills

### 14.1. Skill generar-tablas

Utilizar cuando sea necesario:

- Presentar los datos originales.
- Construir distribuciones de frecuencias.
- Mostrar resultados comparativos.
- Proporcionar una alternativa ante fallos gráficos.

Evitar duplicar información innecesariamente entre tablas y figuras.

### 14.2. Skill referencias-bibliograficas

Utilizar para:

- Verificar las fuentes.
- Formatear citaciones.
- Incorporar DOI.
- Construir referencias APA 7.
- Verificar la correspondencia entre notas de figuras y referencias bibliográficas.

### 14.3. Skill documentos-apa7

Utilizar para:

- Aplicar estilos.
- Verificar márgenes.
- Gestionar alineaciones.
- Configurar tipografía.
- Gestionar numeración y títulos.
- Verificar la presentación académica.

Adaptar el nombre de la Skill al existente en el proyecto.

### 14.4. Skill verificar-documentos

Utilizar para comprobar:

- Objetos gráficos reales.
- Numeración consecutiva.
- Formato de títulos.
- Notas explicativas.
- Citaciones.
- Coherencia visual.
- Referencias bibliográficas.
- Ausencia de marcadores pendientes.

## 15. Procedimiento alternativo ante fallos

### Caso A — QuickChart disponible e inserción soportada

1. Validar los datos.
2. Generar la configuración.
3. Construir la URI.
4. Validar la imagen.
5. Insertar mediante MCP.
6. Aplicar formato APA 7.
7. Verificar el resultado.

Esta constituye la modalidad principal de ejecución.

### Caso B — URI demasiado extensa

1. Compactar la configuración.
2. Eliminar opciones visuales redundantes.
3. Generar una URL corta cuando exista soporte autorizado.
4. Verificar nuevamente la longitud.
5. Ejecutar la inserción.

Si no puede resolverse, aplicar el Caso D.

### Caso C — El usuario proporciona una imagen

Cuando el usuario proporcione una URI HTTPS válida y autorizada:

1. Verificar el recurso.
2. Confirmar su correspondencia con la figura.
3. Insertar mediante `insertInlineImage`.
4. Aplicar formato APA 7.
5. Verificar el resultado.

No publicar automáticamente archivos locales o privados.

### Caso D — QuickChart no disponible o inserción no soportada

Cuando no sea posible generar o insertar la imagen:

1. Informar de la limitación técnica.
2. Conservar el número de figura.
3. Conservar el título.
4. Conservar la nota.
5. Mantener un marcador reservado.
6. Presentar una tabla nativa con los datos cuando resulte pertinente y esté autorizado.
7. Proporcionar instrucciones para la inserción manual.
8. Continuar con el resto del documento.

Marcador recomendado:

```text
[[FIGURA_01_PENDIENTE_DE_INSERCION]]
```

No afirmar que existe una figura visual cuando únicamente se ha incorporado una tabla de datos.

### Caso E — Error de autenticación

Detener las operaciones MCP.

Informar:

- Herramienta afectada.
- Error original.
- Operación que no pudo ejecutarse.
- Documento afectado.
- Elementos pendientes.

No intentar evadir la autenticación mediante herramientas alternativas.

## 16. Seguridad y privacidad

QuickChart es un servicio externo al ecosistema de Google.

Los datos enviados pueden formar parte de la URL, solicitudes HTTP o registros técnicos del servicio.

Por lo tanto:

- No enviar información personal identificable.
- No enviar nombres de estudiantes.
- No enviar números de documentos de identidad.
- No enviar datos médicos.
- No enviar información financiera confidencial.
- No enviar datos empresariales privados.
- No enviar tokens OAuth.
- No enviar claves API.
- No enviar identificadores privados de documentos.
- No enviar credenciales.
- No enviar información institucional restringida.

Utilizar exclusivamente datos públicos, agregados, anonimizados o simulados que estén autorizados para su procesamiento externo.

La anonimización debe ser suficiente para impedir razonablemente la identificación de personas.

Cuando la información sea sensible, no utilizar QuickChart.

Proponer generación local o inserción manual mediante un mecanismo previamente autorizado.

No modificar los permisos de Google Drive para hacer públicos archivos privados.

No hacer públicas carpetas completas.

No utilizar servicios de acortamiento de URL no autorizados.

No incluir credenciales en URL de imágenes.

No transmitir el contenido completo del documento a QuickChart.

## 17. Restricciones operativas

- No inventar datos estadísticos.
- No inventar fuentes bibliográficas.
- No inventar identificadores de documentos.
- No inventar URL de imágenes.
- No inventar herramientas MCP.
- No asumir operaciones que no estén expuestas por las herramientas.
- No modificar documentos mediante APIs REST directas, Python, Node.js o automatización del navegador.
- No utilizar Cloudinary, ImgBB ni otros servicios de almacenamiento sin autorización.
- No instalar dependencias innecesarias.
- No ejecutar scripts locales de generación gráfica sin respetar las Rules del proyecto.
- No crear documentos adicionales cuando el usuario solicita modificar uno existente.
- No duplicar figuras durante reintentos.
- No eliminar contenido académico existente.
- No eliminar marcadores antes de confirmar la inserción.
- No presentar datos simulados como evidencia científica.
- No afirmar que una gráfica fue insertada sin confirmación documental.

Las herramientas auxiliares autorizadas para codificación de URI y solicitudes HTTP a QuickChart no constituyen mecanismos alternativos de edición de Google Docs.

## 18. Control de errores y reintentos

Cuando ocurra un error:

1. Identificar si corresponde a datos, configuración, URI, servicio externo, autenticación o MCP.
2. Registrar el mensaje original.
3. Corregir únicamente la causa identificada.
4. Verificar el estado del documento antes de reintentar.
5. Realizar un máximo de dos reintentos técnicos razonables.
6. Evitar duplicar figuras.
7. Conservar los elementos existentes.
8. Informar cuando sea necesaria una intervención del usuario.

No realizar reintentos ante errores de autenticación sin que las credenciales hayan sido corregidas.

No repetir indefinidamente solicitudes fallidas.

## 19. Criterios de validación

Una figura se considera completada técnicamente cuando:

- Los datos están identificados y validados.
- El tipo de gráfica es metodológicamente apropiado.
- La URI utilizada es válida.
- La inserción MCP fue confirmada.
- `read_doc` muestra un `inlineObjectElement` real.
- El objeto gráfico corresponde al párrafo esperado.
- El número de figura es correcto.
- El título se encuentra en cursiva.
- La nota se encuentra presente cuando corresponde.
- La referencia bibliográfica está incorporada cuando corresponde.
- El texto académico menciona la figura.
- No existe un marcador pendiente para dicha figura.

La presencia de un `inlineObjectElement` confirma la existencia estructural de la imagen, pero no demuestra por sí sola su legibilidad, corrección visual o exactitud científica.

Si no existe capacidad para inspeccionar visualmente la imagen, clasificar la validación visual como pendiente.

## 20. Clasificación de resultados

Clasificar cada figura utilizando uno de los siguientes estados:

- `COMPLETADA`: inserción, estructura y requisitos comprobados.
- `INSERTADA_PENDIENTE_REVISION_VISUAL`: imagen presente, pero sin inspección visual completa.
- `PENDIENTE_DATOS`: información insuficiente.
- `PENDIENTE_URI`: no existe una dirección compatible.
- `PENDIENTE_INSERCION`: imagen generada, pero no incorporada.
- `ERROR_AUTENTICACION`: autorización MCP no disponible.
- `ERROR_SERVICIO_EXTERNO`: QuickChart no disponible o solicitud inválida.
- `NO_SOPORTADA`: operación no expuesta por las herramientas.
- `RESTRINGIDA_PRIVACIDAD`: información no autorizada para servicios externos.

No clasificar una figura como completada si existe evidencia de un fallo.

## 21. Reporte final

Al concluir, presentar un resumen de ejecución.

| Elemento | Resultado |
|---|---|
| Documento | Título real |
| Identificador | documentId real |
| Figuras solicitadas | Cantidad |
| Gráficas generadas | Cantidad |
| Diagramas generados | Cantidad |
| Imágenes insertadas | Cantidad |
| Figuras verificadas | Cantidad |
| Figuras pendientes | Cantidad |
| Proveedor gráfico | QuickChart |
| Formato | APA 7 |
| Estado | Resultado general |

Para cada figura, indicar:

- Número.
- Título.
- Tipo de visualización.
- Fuente de los datos.
- Herramienta utilizada.
- Estado de inserción.
- Estado de validación.
- Limitaciones detectadas.

Entregar el enlace del documento real de Google Docs.

No entregar enlaces inventados ni declarar operaciones no ejecutadas.

## 22. Documentación técnica oficial

Consultar las siguientes referencias cuando sea necesario verificar la compatibilidad de una operación:

- QuickChart: https://quickchart.io/documentation/
- QuickChart API parameters: https://quickchart.io/documentation/usage/parameters/
- QuickChart Short URLs: https://quickchart.io/documentation/usage/short-urls-and-templates/
- QuickChart Graphviz: https://quickchart.io/documentation/graphviz-api/
- Chart.js: https://www.chartjs.org/docs/latest/
- Graphviz DOT: https://graphviz.org/doc/info/lang.html
- Google Docs Inline Images: https://developers.google.com/workspace/docs/api/how-tos/images
- Google Docs Requests: https://developers.google.com/workspace/docs/api/reference/rest/v1/documents/request
- APA Style Figures: https://apastyle.apa.org/style-grammar-guidelines/tables-figures/figures

## 23. Principio fundamental

La finalidad de esta Skill es producir visualizaciones académicas útiles, metodológicamente correctas y verificables.

La automatización nunca debe tener prioridad sobre la integridad científica, la privacidad, la transparencia ni la calidad documental.

Generar las figuras de manera autónoma cuando existan datos suficientes, herramientas compatibles y autorización para utilizar QuickChart.

Solicitar intervención del usuario únicamente cuando exista una limitación indispensable que no pueda resolverse mediante las capacidades autorizadas.
