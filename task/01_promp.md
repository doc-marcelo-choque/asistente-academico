# Proyecto: Asistente Académico Inteligente con MCP

Actúa como un arquitecto de software senior especializado en agentes de inteligencia artificial, Model Context Protocol (MCP), Google Workspace y automatización de documentos académicos.

Construye un proyecto completo, modular, reutilizable y portable denominado `asistente-academico`, utilizando las capacidades nativas de Google Antigravity IDE.

## 1. Objetivo del proyecto

Desarrollar un asistente académico capaz de generar documentos universitarios directamente en Google Docs utilizando los servidores MCP oficiales de Google Docs y Google Drive.

El asistente debe recuperar automáticamente los datos permanentes del estudiante y de la universidad, generar portadas, estructurar documentos, aplicar formato académico, insertar tablas, incorporar gráficas cuando sea técnicamente posible y gestionar referencias bibliográficas verificables.

El usuario únicamente deberá proporcionar los datos variables de cada trabajo académico.

## 2. Restricciones tecnológicas

- Utilizar los servidores MCP oficiales de Google.
- No desarrollar servidores MCP personalizados.
- No utilizar comandos gdrive, gdocs ni gwscli.
- No utilizar automatización del navegador para editar documentos.
- No instalar plugins alternativos de Google Workspace.
- No utilizar Python ni Node.js como mecanismo alternativo para crear documentos.
- Utilizar las capacidades nativas de Antigravity: Skills, Rules y Workflows.
- No solicitar, imprimir ni almacenar credenciales reales durante la construcción del proyecto.
- No modificar automáticamente la configuración global de Antigravity.
- Si una herramienta MCP falla, informar del error original sin recurrir a mecanismos alternativos.

## 3. Estructura del proyecto

Crear la siguiente estructura de archivos y directorios:

```text
asistente-academico/
├── .agents/
│   ├── rules/
│   │   ├── uso-mcp.md
│   │   ├── formato-academico.md
│   │   ├── integridad-academica.md
│   │   └── seguridad.md
│   ├── skills/
│   │   ├── documentos-apa7/
│   │   │   └── SKILL.md
│   │   ├── generar-portadas/
│   │   │   └── SKILL.md
│   │   ├── generar-tablas/
│   │   │   └── SKILL.md
│   │   ├── generar-graficas/
│   │   │   └── SKILL.md
│   │   ├── referencias-bibliograficas/
│   │   │   └── SKILL.md
│   │   └── verificar-documentos/
│   │       └── SKILL.md
│   └── workflows/
│       ├── generar-informe.md
│       ├── generar-ensayo.md
│       ├── generar-monografia.md
│       └── verificar-documento.md
├── configuracion/
│   ├── estudiante.json
│   ├── universidad.json
│   └── formato.json
├── plantillas/
│   ├── portada.md
│   ├── informe.md
│   ├── ensayo.md
│   └── monografia.md
├── ejemplos/
│   ├── solicitud-informe.md
│   ├── solicitud-ensayo.md
│   └── solicitud-monografia.md
├── docs/
│   ├── arquitectura.md
│   ├── herramientas-mcp.md
│   └── solucion-problemas.md
├── mcp_config.example.json
├── .gitignore
└── README.md
```

Antes de crear los archivos, consulta las capacidades y convenciones disponibles en la instalación actual de Antigravity. Si alguna ruta o formato de Rules, Skills o Workflows no es compatible, utiliza la convención soportada y documenta el cambio.

## 4. Configuración permanente del estudiante

Crear `configuracion/estudiante.json` con la siguiente estructura:

```json
{
    "nombre_completo": "Marcelo Pablo Choque Saire",
    "carrera": "",
    "facultad": "",
    "semestre": "",
    "ciudad": "La Paz",
    "pais": "Bolivia"
}
```

Los campos vacíos deberán ser completados posteriormente por el usuario.

No inventar datos personales ni institucionales.

El asistente deberá consultar este archivo antes de generar cualquier documento académico.

## 5. Configuración institucional

Crear `configuracion/universidad.json`:

```json
{
    "nombre": "",
    "sigla": "",
    "facultad": "",
    "carrera": "",
    "sede": "",
    "ciudad": "La Paz",
    "pais": "Bolivia",
    "logo_url": "",
    "plantilla_google_docs_id": ""
}
```

Si existe una plantilla institucional de Google Docs, permitir que el asistente la utilice mediante el MCP de Google Drive.

Si no existe, generar la portada mediante las herramientas disponibles de Google Docs.

## 6. Configuración del formato académico

Crear `configuracion/formato.json`:

```json
{
    "norma": "APA 7",
    "idioma": "es",
    "pagina": {
        "tamano": "A4",
        "margen_superior_cm": 2.54,
        "margen_inferior_cm": 2.54,
        "margen_izquierdo_cm": 2.54,
        "margen_derecho_cm": 2.54
    },
    "texto": {
        "fuente": "Times New Roman",
        "tamano_pt": 12,
        "interlineado": 2.0,
        "alineacion": "izquierda",
        "sangria_primera_linea_cm": 1.27
    },
    "referencias": {
        "orden": "alfabetico",
        "sangria_francesa_cm": 1.27,
        "verificar_fuentes": true
    },
    "portada": {
        "habilitada": true,
        "pagina_independiente": true
    },
    "numeracion_paginas": true
}
```

Distinguir entre las normas APA 7 y las preferencias institucionales. El tamaño A4 será una configuración institucional del proyecto, no una exigencia universal de APA 7.

## 7. Reglas del agente

### uso-mcp.md

Establecer las siguientes reglas:

- Utilizar googleDrive para crear, localizar y copiar documentos.
- Utilizar googleDocs para leer y modificar documentos.
- Descubrir las herramientas reales disponibles antes de invocarlas.
- No inventar nombres de herramientas ni parámetros.
- Verificar los documentos después de modificarlos.
- Devolver el identificador y enlace del documento creado.
- No ejecutar comandos de terminal como alternativa al MCP.
- Detener la operación si existe un error de autorización.

### formato-academico.md

Definir las reglas de presentación académica, incluyendo:

- Portada institucional.
- Jerarquía de títulos.
- Formato de párrafos.
- Márgenes.
- Interlineado.
- Numeración de páginas.
- Tablas y figuras.
- Citaciones dentro del texto.
- Referencias bibliográficas.
- Configuraciones particulares de la universidad.

### integridad-academica.md

Establecer que:

- No se deben inventar autores, DOI, ISBN, revistas ni publicaciones.
- No se deben presentar datos ficticios como resultados reales.
- Las afirmaciones académicas deben sustentarse cuando corresponda.
- Las referencias deben ser verificables.
- Los datos simulados deben identificarse explícitamente.
- El usuario debe revisar el documento antes de entregarlo.

### seguridad.md

Establecer que:

- Nunca se deben solicitar tokens mediante el chat.
- Nunca se deben imprimir credenciales en respuestas.
- No se deben guardar tokens reales dentro del repositorio.
- No se deben enviar credenciales a GitHub.
- No se deben leer archivos privados de autenticación sin autorización.
- No se debe modificar la configuración global del IDE sin autorización.
- Los archivos de configuración compartidos deben contener exclusivamente valores de ejemplo.

## 8. Creación de Skills

Cada archivo SKILL.md debe contener los metadatos requeridos por Antigravity, una descripción clara, condiciones de activación, procedimiento de ejecución, restricciones y criterios de validación.

### Skill: documentos-apa7

Responsabilidades:

- Consultar los archivos de configuración.
- Interpretar la solicitud académica.
- Organizar el contenido.
- Aplicar formato APA 7.
- Coordinar las demás Skills.
- Crear y editar documentos mediante MCP.
- Verificar el resultado.

### Skill: generar-portadas

Generar portadas utilizando los datos permanentes del estudiante y de la universidad.

Solicitar únicamente los datos variables que falten:

- Materia.
- Título.
- Docente.
- Fecha de presentación.
- Gestión académica.
- Tipo de trabajo.

No volver a solicitar información que ya se encuentre en los archivos JSON.

### Skill: generar-tablas

Generar tablas nativas y editables de Google Docs.

Incluir:

- Número de tabla.
- Título descriptivo.
- Encabezados.
- Datos organizados.
- Notas y fuentes cuando corresponda.
- Formato académico.
- Validación de filas y columnas.

No representar tablas mediante caracteres ASCII ni imágenes cuando sea posible utilizar tablas nativas.

### Skill: generar-graficas

Permitir la generación de gráficas de:

- Barras.
- Líneas.
- Dispersión.
- Distribución de frecuencias.
- Histogramas.
- Gráficas circulares cuando sean pertinentes.

Antes de generar una gráfica, verificar que existan datos suficientes y herramientas compatibles.

Si los MCP disponibles no permiten crear o insertar gráficas, informar de la limitación y proponer una alternativa para aprobación del usuario.

No afirmar que una gráfica fue insertada si no existe realmente en el documento.

### Skill: referencias-bibliograficas

Gestionar:

- Citaciones narrativas.
- Citaciones parentéticas.
- Artículos científicos.
- Libros.
- Documentación técnica.
- Páginas institucionales.
- DOI.
- Referencias en formato APA 7.

Verificar las fuentes mediante herramientas autorizadas cuando estén disponibles.

Si no existe acceso a fuentes verificables, solicitar referencias al usuario o identificar claramente las referencias pendientes de comprobación.

### Skill: verificar-documentos

Utilizar las herramientas MCP de lectura para comprobar:

- Existencia del documento.
- Título.
- Portada.
- Secciones.
- Tablas.
- Figuras.
- Referencias.
- Formato.
- Integridad del contenido.

Distinguir entre elementos verificados, elementos pendientes y operaciones no soportadas.

## 9. Workflows

Crear workflows reutilizables para generar informes, ensayos y monografías.

El workflow generar-informe deberá seguir este procedimiento:

1. Interpretar la solicitud.
2. Recuperar los datos permanentes.
3. Identificar los datos variables faltantes.
4. Solicitar únicamente información indispensable.
5. Verificar la disponibilidad de los MCP.
6. Planificar la estructura del documento.
7. Crear el documento mediante Google Drive MCP.
8. Generar la portada.
9. Redactar las secciones.
10. Aplicar formato académico.
11. Insertar tablas.
12. Insertar gráficas cuando exista soporte.
13. Incorporar citaciones y referencias.
14. Leer nuevamente el documento.
15. Validar el resultado.
16. Entregar el enlace final.

Los workflows de ensayo y monografía deberán adaptar este procedimiento a sus respectivas estructuras académicas.

## 10. Plantillas académicas

Crear plantillas Markdown que definan la estructura de los documentos.

### Informe

- Portada.
- Introducción.
- Objetivos.
- Marco teórico.
- Desarrollo.
- Resultados o análisis.
- Conclusiones.
- Referencias bibliográficas.
- Anexos opcionales.

### Ensayo

- Portada.
- Introducción.
- Tesis o postura.
- Desarrollo argumentativo.
- Discusión.
- Conclusión.
- Referencias bibliográficas.

### Monografía

- Portada.
- Resumen.
- Índice.
- Introducción.
- Planteamiento del problema.
- Objetivos.
- Marco teórico.
- Metodología, cuando corresponda.
- Desarrollo.
- Discusión.
- Conclusiones.
- Referencias bibliográficas.
- Anexos.

Las plantillas deberán permitir adaptar su estructura a las instrucciones específicas de cada docente.

## 11. Configuración MCP de ejemplo

Crear `mcp_config.example.json` con el siguiente contenido:

```json
{
    "mcpServers": {
        "googleDocs": {
            "serverUrl": "https://docsmcp.googleapis.com/mcp/v1",
            "headers": {
                "Authorization": "Bearer REEMPLAZAR_CON_ACCESS_TOKEN"
            }
        },
        "googleDrive": {
            "serverUrl": "https://drivemcp.googleapis.com/mcp/v1",
            "headers": {
                "Authorization": "Bearer REEMPLAZAR_CON_ACCESS_TOKEN"
            }
        }
    }
}
```

Este archivo es exclusivamente una plantilla documental.

No debe contener credenciales reales ni ser utilizado automáticamente como configuración activa.

## 12. README.md completo

Crear un README profesional, detallado y orientado a estudiantes universitarios.

Debe incluir las siguientes secciones:

### 12.1. Descripción del proyecto

Explicar:

- Qué es MCP.
- Qué es un servidor MCP remoto.
- Qué es OAuth 2.0.
- Qué son las Skills, Rules y Workflows.
- Cómo se relacionan estos componentes.

### 12.2. Requisitos

- Google Antigravity IDE.
- Cuenta de Google.
- Proyecto en Google Cloud.
- Cliente OAuth autorizado para agentes de IA, cuando corresponda.
- Conexión a Internet.

### 12.3. Configuración de Google Cloud

Explicar paso a paso:

1. Crear un proyecto en Google Cloud.
2. Habilitar Google Docs API.
3. Habilitar Google Drive API.
4. Habilitar Google Docs MCP API.
5. Habilitar Google Drive MCP API.
6. Configurar Google Auth Platform.
7. Crear un cliente OAuth de tipo aplicación web para OAuth Playground.
8. Registrar la URI de redireccionamiento:

```text
https://developers.google.com/oauthplayground
```

9. Configurar los usuarios de prueba si corresponde.
10. Obtener el Client ID y Client Secret.

### 12.4. Obtener el Access Token de manera segura

Explicar cómo utilizar la herramienta oficial:

https://developers.google.com/oauthplayground/

Incluir los pasos:

1. Abrir OAuth Playground.
2. Presionar el engranaje de configuración.
3. Activar Use your own OAuth credentials.
4. Introducir las credenciales directamente en la herramienta oficial de Google.
5. Seleccionar Access type Offline.
6. Seleccionar los scopes necesarios.
7. Autorizar la cuenta de Google.
8. Intercambiar el código de autorización por tokens.
9. Copiar el Access Token.

Recomendar inicialmente los siguientes scopes, sujetos a la compatibilidad de las herramientas MCP:

```text
https://www.googleapis.com/auth/drive.readonly
https://www.googleapis.com/auth/drive.file
https://www.googleapis.com/auth/documents
```

Explicar que el acceso completo a Google Drive solo debe solicitarse cuando sea indispensable.

### 12.5. Configurar el token en Antigravity

Explicar cómo:

1. Abrir Manage MCP Servers.
2. Seleccionar View raw config.
3. Identificar el archivo de configuración global que realmente utiliza la instalación.
4. Copiar la estructura de mcp_config.example.json.
5. Reemplazar manualmente el marcador por el Access Token.
6. Conservar los demás servidores existentes.
7. Guardar la configuración.
8. Presionar Refresh o recargar el IDE.
9. Comprobar las herramientas disponibles.

Aclarar que almacenar el Access Token en el encabezado Authorization de un JSON local es una solución temporal para pruebas y que el token queda almacenado en texto plano.

Recomendar proteger ese archivo mediante los permisos del sistema operativo y mantenerlo fuera del repositorio.

Si la versión instalada admite almacenamiento seguro de secretos o referencias a variables de entorno en encabezados HTTP, documentar esa alternativa únicamente después de verificar su compatibilidad.

No inventar sintaxis de variables de entorno que Antigravity no soporte.

### 12.6. Renovación del Access Token

Explicar:

- El Access Token normalmente dura aproximadamente una hora.
- El Refresh Token permite obtener nuevos Access Tokens.
- El Refresh Token no se utiliza directamente en el encabezado Authorization.
- OAuth Playground permite renovar el Access Token.
- El nuevo token debe actualizarse en Antigravity si se utiliza un encabezado estático.
- La renovación en Playground no actualiza automáticamente el IDE.
- Las aplicaciones externas en modo Testing pueden tener Refresh Tokens con una duración limitada.
- La autenticación OAuth nativa es preferible cuando la instalación la soporta correctamente.

No desarrollar scripts de renovación automática en esta primera versión.

### 12.7. Seguridad de las credenciales

Incluir recomendaciones explícitas:

- No guardar tokens en estudiante.json ni universidad.json.
- No incluir credenciales en Skills, Rules o Workflows.
- No publicar tokens en GitHub.
- No introducir tokens en el chat del agente.
- No compartir capturas que muestren credenciales.
- No utilizar tokens de otros estudiantes.
- Revocar las autorizaciones cuando exista una exposición accidental.
- Utilizar un gestor de contraseñas o el almacén seguro del sistema operativo para conservar credenciales de larga duración.
- Utilizar permisos OAuth mínimos.
- Mantener los archivos privados fuera del repositorio.

Incluir el enlace para administrar y revocar conexiones:

https://myaccount.google.com/connections

### 12.8. Pruebas de funcionamiento

Documentar ejemplos de prompts para:

- Enumerar herramientas MCP.
- Listar documentos.
- Crear un documento.
- Insertar texto.
- Aplicar formato.
- Crear tablas.
- Leer y verificar documentos.
- Generar un informe académico completo.

### 12.9. Solución de errores frecuentes

Explicar los posibles problemas:

- 401 Unauthorized.
- invalid_client.
- redirect_uri_mismatch.
- insufficient_scope.
- Token expirado.
- Servidor MCP no detectado.
- Herramientas deshabilitadas.
- Error de autenticación de Antigravity.
- Operaciones no soportadas por las herramientas MCP.

No atribuir automáticamente todos