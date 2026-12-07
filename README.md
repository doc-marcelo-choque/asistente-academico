# Asistente Académico Inteligente con MCP (`asistente-academico`)

Proyecto modular, reutilizable y portable para **Google Antigravity IDE** que automatiza la creación, estructuración, aplicación de formato académico (**APA 7ª edición** e institucional) y verificación de trabajos universitarios (informes, ensayos y monografías) directamente como documentos nativos de **Google Docs**, utilizando exclusivamente los servidores **MCP oficiales de Google Docs y Google Drive**.

---

## 1. Descripción del proyecto

Este asistente permite que un estudiante universitario configure **una sola vez** sus datos permanentes (`configuracion/estudiante.json`), los datos de su institución (`configuracion/universidad.json`) y las reglas editoriales (`configuracion/formato.json`). A partir de ese momento, para cada entrega académica únicamente necesita indicar los **datos variables** del trabajo (materia, título, docente, fecha y pautas específicas del tema), y el agente construye y verifica el documento real en su cuenta de Google Drive / Google Docs.

### Conceptos fundamentales

- **¿Qué es MCP (Model Context Protocol)?**
  Es un estándar abierto que conecta modelos de inteligencia artificial con fuentes de datos y herramientas externas mediante esquemas tipados y seguros. En lugar de depender de scripts improvisados o automatización de clics en el navegador, el agente invoca funciones declarativas con parámetros validados (como `create_file`, `read_doc` o `update_doc`).
- **¿Qué es un servidor MCP remoto?**
  Es un servicio alojado en la nube accesible por HTTPS (mediante el transporte *Streamable HTTP*) que expone herramientas directamente desde el proveedor oficial. En este proyecto utilizamos los endpoints oficiales de Google (`https://drivemcp.googleapis.com/mcp/v1` y `https://docsmcp.googleapis.com/mcp/v1`), sin instalar ni mantener servidores intermedios propios.
- **¿Qué es OAuth 2.0?**
  Es el protocolo estándar de autorización delegada que permite otorgar acceso temporal y acotado (*scopes*) a tu cuenta de Google Docs y Google Drive mediante tokens de acceso (*Access Tokens*), sin entregar jamás la contraseña de tu cuenta de Google.
- **¿Qué son las Rules, Skills y Workflows en Antigravity?**
  - **Rules (`.agents/rules/*.md` y `AGENTS.md`):** Reglas permanentes siempre activas que fijan los límites del agente (uso exclusivo de MCP, normas APA 7, integridad bibliográfica sin inventar referencias y prohibición total de exponer secretos).
  - **Skills (`.agents/skills/*/SKILL.md`):** Módulos especializados de conocimiento procedimental que Antigravity activa bajo demanda según la tarea (aplicar APA 7, construir portadas, diseñar tablas nativas editables, gestionar gráficas, formatear referencias verificables y auditar documentos).
  - **Workflows (`.agents/workflows/*.md` y Skills `/generar-*`):** Recetas ordenadas de extremo a extremo (16 pasos) para producir un informe, un ensayo, una monografía o auditar un documento existente. *(Nota: el proyecto incluye tanto `.agents/workflows/*.md` como sus equivalentes modernos en `.agents/skills/` para habilitar comandos como `/generar-informe`, `/generar-ensayo` y `/generar-monografia` en la versión actual de Antigravity; consulta [docs/arquitectura.md](docs/arquitectura.md)).*
- **¿Cómo se relacionan estos componentes?**
  Cuando envías una solicitud, las **Rules** aseguran el cumplimiento ético, técnico y de seguridad; el **Workflow** traza el plan paso a paso; las **Skills** leen tu `configuracion/*.json` y las `plantillas/*.md` para traducir el trabajo en operaciones exactas; y los **servidores MCP remotos** autenticados con **OAuth 2.0** crean, formatean y verifican el documento directamente en tu Google Docs.

---

## 2. Requisitos

Antes de utilizar el asistente, asegúrate de contar con:

1. **Google Antigravity IDE** instalado en tu equipo.
2. **Cuenta de Google** activa (personal `@gmail.com` o institucional de Google Workspace).
3. **Proyecto en Google Cloud** con acceso a la consola de administración (`https://console.cloud.google.com/`).
4. **Cliente OAuth 2.0** creado en tu proyecto de Google Cloud (habilitando la opción de cliente autorizado para agentes de IA cuando la consola de Google Auth Platform lo ofrezca o requiera en tu cuenta).
5. **Conexión a Internet** activa para comunicarse con los endpoints MCP remotos de Google.

---

## 3. Configuración de Google Cloud (Paso a paso)

Sigue estos pasos una única vez para habilitar los servicios oficiales en tu cuenta de Google Cloud:

1. **Crear un proyecto en Google Cloud:**
   - Ingresa a https://console.cloud.google.com/.
   - En el selector superior de proyectos, haz clic en **New Project** (*Nuevo proyecto*), asígnale un nombre (por ejemplo, `asistente-academico-mcp`) y presiona **Create**. Asegúrate de tener ese proyecto seleccionado.
2. **Habilitar Google Docs API:**
   - Ve a **APIs & Services → Library** (*Biblioteca*).
   - Busca **Google Docs API** (`docs.googleapis.com`) y haz clic en **Enable** (*Habilitar*).
3. **Habilitar Google Drive API:**
   - En la misma biblioteca, busca **Google Drive API** (`drive.googleapis.com`) y haz clic en **Enable**.
4. **Habilitar Google Docs MCP API:**
   - Busca **Google Docs MCP API** (`docsmcp.googleapis.com`) en la biblioteca de APIs (o mediante Cloud Shell con `gcloud services enable docsmcp.googleapis.com`) y habilítala.
5. **Habilitar Google Drive MCP API:**
   - Busca **Google Drive MCP API** (`drivemcp.googleapis.com`) (o ejecuta `gcloud services enable drivemcp.googleapis.com`) y habilítala.
6. **Configurar Google Auth Platform (Pantalla de consentimiento OAuth):**
   - Dirígete a **Google Auth Platform** (o **APIs & Services → OAuth consent screen**).
   - Haz clic en **Get started**, define el nombre de la aplicación (p. ej., `Asistente Academico Local`), ingresa tu correo de contacto, selecciona **External** (*Externo*) si usas una cuenta `@gmail.com` personal (o *Internal* si tu organización Workspace lo permite) y guarda la configuración inicial.
7. **Crear un cliente OAuth de tipo Aplicación web para OAuth Playground:**
   - Entra en **Google Auth Platform → Clients** (o **APIs & Services → Credentials → + Create Credentials → OAuth client ID**).
   - En **Application type**, selecciona **Web application** (*Aplicación web*).
   - *(Si la interfaz muestra la casilla para autorizar el cliente para agentes de IA, actívala según corresponda).*
8. **Registrar la URI de redireccionamiento autorizada:**
   - En la sección **Authorized redirect URIs**, haz clic en **+ Add URI** y escribe exactamente:
9. Para habilitar rapidamente ingresar a https://developers.google.com/workspace/guides/configure-mcp-servers e ingresar a configuración rápida para uso personal 
```text
https://developers.google.com/oauthplayground
```

   - Haz clic en **Create**.
9. **Configurar los usuarios de prueba (si corresponde):**
   - Si tu aplicación está en tipo *External* y en estado **Testing** (*Prueba*), ve a **Google Auth Platform → Audience** → sección **Test users**, haz clic en **+ Add users** y registra exactamente tu correo de Google. Sin este paso, Google bloqueará el inicio de sesión con `Error 403: access_denied`.
10. **Obtener el Client ID y Client Secret:**
    - Copia y guarda en un gestor de contraseñas seguro tu **Client ID** (`...apps.googleusercontent.com`) y tu **Client Secret** (`GOCSPX-...`). Nunca los pegues dentro del repositorio ni en el chat.

---

## 4. Obtener el Access Token de manera segura

Utiliza exclusivamente la herramienta oficial de Google para desarrolladores:

https://developers.google.com/oauthplayground/

Sigue estos pasos:

1. Abre **Google OAuth 2.0 Playground** en tu navegador.
2. En la esquina superior derecha, presiona el icono del **engranaje** (**OAuth 2.0 configuration**).
3. Marca la casilla **Use your own OAuth credentials**.
4. Introduce tu `OAuth Client ID` y tu `OAuth Client secret` directamente en los campos de esa ventana oficial de Google.
5. Verifica que **Access type** esté seleccionado en **Offline** (esto permite emitir un *Refresh Token* para renovar tu sesión más adelante).
6. En el panel izquierdo (**Step 1 — Select & authorize APIs**), introduce los scopes requeridos en el cuadro *Input your own scopes*:

```text
https://www.googleapis.com/auth/drive.readonly
https://www.googleapis.com/auth/drive.file
https://www.googleapis.com/auth/documents
```

   > **Principio de mínimo privilegio:** Estos tres permisos son suficientes para listar/buscar tus documentos de referencia (`drive.readonly`), crear y gestionar los documentos generados por el asistente (`drive.file`) y editar su contenido y formato en Google Docs (`documents`). El permiso de acceso completo a Drive (`https://www.googleapis.com/auth/drive`) **solo debe solicitarse cuando sea estrictamente indispensable** (por ejemplo, si necesitas modificar archivos antiguos creados fuera de esta aplicación OAuth y la operación lo exige).

7. Haz clic en **Authorize APIs**, selecciona tu cuenta de Google y aprueba los permisos solicitados (si aparece el aviso de *Google hasn't verified this app* por estar en modo *Testing* personal, selecciona *Continue*).
8. En **Step 2 — Exchange authorization code for tokens**, haz clic en el botón **Exchange authorization code for tokens**.
9. Copia el valor del campo **Access token** (comienza con `ya29.`).

---

## 5. Configurar el token en Antigravity

Para registrar los servidores MCP con tu token de acceso en Antigravity IDE:

1. En el panel lateral del agente de Antigravity IDE, abre el menú de opciones (`...`) y selecciona **MCP Servers → Manage MCP Servers** *(o accede desde la sección **Customizations → Installed → MCP Servers** según tu versión del IDE)*.
2. Selecciona **View raw config** (*o Copy Config File Path*) para abrir el archivo de configuración real.
3. Identifica la ruta exacta del archivo global que utiliza tu instalación (habitualmente `~/.gemini/config/mcp_config.json` en Linux/macOS o `C:\Users\<Usuario>\.gemini\config\mcp_config.json` en Windows).
4. Abre como referencia la plantilla documental [mcp_config.example.json](mcp_config.example.json) incluida en este repositorio y copia los bloques `"googleDocs"` y `"googleDrive"` dentro de `"mcpServers"`.
5. Reemplaza manualmente el marcador `REEMPLAZAR_CON_ACCESS_TOKEN` por tu **Access Token** real (`Bearer ya29....`) en ambos servidores.
6. **Conserva intactos los demás servidores MCP** que ya tuvieras configurados previamente dentro del objeto `"mcpServers"`.
7. Guarda el archivo `mcp_config.json`.
8. Regresa a **Manage MCP Servers** y presiona **Refresh**, o abre la paleta de comandos (`Ctrl + Shift + P` / `Cmd + Shift + P`) y ejecuta **`Developer: Reload Window`**.
9. Comprueba que `googleDrive` y `googleDocs` aparezcan activos y con sus herramientas habilitadas (`create_file`, `copy_file`, `search_files`, `read_doc`, `update_doc`, etc.).

> **Advertencia importante sobre almacenamiento local:** Colocar el *Access Token* en el encabezado `Authorization` de un archivo JSON local es una **solución práctica y temporal para pruebas y sesiones de trabajo**, pero debes tener presente que el token queda **almacenado en texto plano** en tu disco.
> - Protege ese archivo mediante los permisos de usuario de tu sistema operativo (acceso restringido únicamente a tu cuenta local).
> - Mantén siempre tu `mcp_config.json` activo **fuera del repositorio** (este proyecto ya bloquea `mcp_config.json` y `.agents/mcp_config.json` en [.gitignore](.gitignore)).
> - **Nota verificada sobre variables de entorno:** En la documentación oficial verificada de la instalación actual de Antigravity, el bloque `"env"` solo aplica a servidores locales `Stdio` y **no está documentada la interpolación de variables de entorno dentro de encabezados HTTP (`headers`)**. Por rigor técnico, este proyecto no inventa sintaxis como `${TOKEN}` que el transporte HTTP podría enviar literalmente provocando errores `401`.

---

## 6. Renovación del Access Token

Ten en cuenta el ciclo de vida de los tokens OAuth 2.0 de Google durante tus sesiones de estudio:

- **Duración aproximada de 1 hora:** Por diseño de seguridad de Google, todo *Access Token* (`ya29....`) caduca aproximadamente a los **60 minutos** de haberse emitido.
- **Función del Refresh Token:** Al haber elegido *Access type: Offline* en OAuth Playground, Google emite también un *Refresh Token* (`1//...`), cuya única función es solicitar nuevos *Access Tokens* sin repetir toda la pantalla de permisos.
- **No uses el Refresh Token en `Authorization`:** El encabezado `"Authorization": "Bearer ..."` de `mcp_config.json` **solo acepta un Access Token**, nunca un Refresh Token.
- **Cómo renovar desde OAuth Playground:** En el **Step 2** de OAuth Playground, si aún conservas la pestaña abierta (o pegando tu *Refresh Token* junto con tus credenciales OAuth en el engranaje), presiona **Refresh access token** para obtener al instante un nuevo `Access Token`.
- **Actualización manual en Antigravity:** Renovar el token en OAuth Playground **no actualiza automáticamente tu IDE**. Debes pegar el nuevo `Access Token` en tu `mcp_config.json` local, guardar y recargar/refrescar los servidores MCP en Antigravity.
- **Límite en modo Testing:** Si tu proyecto en Google Cloud permanece como aplicación externa en estado **Testing**, Google puede limitar la validez del *Refresh Token* (normalmente a **7 días**), tras lo cual simplemente vuelves a autorizar en el Step 1 de Playground.
- **Preferencia por OAuth nativo:** Cuando tu versión de Antigravity IDE soporte de extremo a extremo el flujo OAuth interactivo directo contra los endpoints MCP de Google sin rechazos de transporte, ese mecanismo nativo es preferible frente al encabezado estático porque gestiona la renovación interna de tokens. *(En esta primera versión del proyecto no se incluyen scripts externos de renovación automática).*

---

## 7. Seguridad de las credenciales

Cumple estrictamente estas prácticas de seguridad en todo momento:

- **No guardes tokens ni secretos** en `configuracion/estudiante.json`, `configuracion/universidad.json` ni `configuracion/formato.json`.
- **No incluyas credenciales** dentro de archivos de Skills (`.agents/skills/`), Rules (`.agents/rules/`) ni Workflows (`.agents/workflows/`).
- **No publiques jamás tokens, `client_secret` ni archivos `mcp_config.json` reales en GitHub**, GitLab o repositorios compartidos.
- **No introduzcas tokens ni secretos en el chat del agente.** Configúralos únicamente tú mismo editando tu archivo privado fuera del repositorio.
- **No compartas capturas de pantalla, grabaciones o pantallas en videollamada** donde se visualice tu `mcp_config.json` activo o la ventana de OAuth Playground con tokens visibles.
- **No utilices tokens de otros estudiantes ni prestes los tuyos:** cada token actúa en nombre de la cuenta personal de Google que lo autorizó.
- **Usa un gestor de contraseñas** o el almacén seguro del sistema operativo para resguardar tu `Client ID`, `Client Secret` y `Refresh Token`.
- **Aplica permisos OAuth mínimos:** solicita únicamente los *scopes* necesarios para la tarea.
- **Mantén todos los archivos privados de autenticación** (`client_secret_*.json`, `mcp_config.json`) fuera de la carpeta del repositorio o verificados en `.gitignore` antes de hacer `git status` / `git commit`.
- **Revocación inmediata ante exposición accidental:** si sospechas que un token o credencial quedó expuesto, revoca de inmediato el acceso desde el panel oficial de conexiones de tu cuenta de Google (y rota el *Client Secret* en Google Cloud Console):

https://myaccount.google.com/connections

---

## 8. Personalización de tus datos permanentes

Antes de generar tu primer trabajo académico, completa una sola vez tus datos en la carpeta `configuracion/`:

1. **[configuracion/estudiante.json](configuracion/estudiante.json):** Completa tu `carrera`, `facultad` y `semestre` (tu nombre y ciudad ya tienen la estructura base lista).
2. **[configuracion/universidad.json](configuracion/universidad.json):** Completa el `nombre`, `sigla`, `facultad`, `carrera` y `sede` de tu universidad. Si cuentas con un documento plantilla institucional en tu Google Drive, puedes colocar su ID en `plantilla_google_docs_id`; si lo dejas vacío `""`, el asistente construirá la portada nativamente en Google Docs.
3. **[configuracion/formato.json](configuracion/formato.json):** Ya viene preconfigurado con **APA 7** en español, tamaño institucional **A4**, márgenes de **2,54 cm**, **Times New Roman 12 pt**, interlineado **2.0**, sangría de primera línea de **1,27 cm** y sangría francesa de **1,27 cm** en referencias.

---

## 9. Pruebas de funcionamiento

Una vez configurado tu token en Antigravity, ejecuta estas pruebas progresivas en el chat del agente para validar cada capacidad MCP:

### 9.1. Enumerar herramientas MCP disponibles
```text
Enumera las herramientas MCP reales disponibles actualmente en los servidores googleDrive y googleDocs, indicando brevemente para qué sirve cada una.
```

### 9.2. Listar documentos recientes en Google Drive
```text
Utiliza exclusivamente el MCP googleDrive para listar mis 5 archivos más recientes sin fragmentos de contenido, mostrando su título, tipo MIME e identificador.
```

### 9.3. Crear un documento nativo en Google Docs
```text
Utiliza exclusivamente googleDrive MCP para crear un documento nativo de Google Docs llamado "Prueba Asistente Académico MCP" y devuélveme su identificador y enlace.
```

### 9.4. Insertar texto estructurado
```text
Utiliza googleDocs MCP sobre el documento "Prueba Asistente Académico MCP" para insertar un título de nivel 1 "Marco Conceptual" y dos párrafos explicativos sobre sistemas distribuidos.
```

### 9.5. Aplicar formato académico APA 7 e institucional
```text
Aplica mediante googleDocs MCP al documento anterior el formato definido en configuracion/formato.json: hoja A4, márgenes de 2,54 cm, fuente Times New Roman de 12 puntos, interlineado doble, título centrado en negrita y sangría de primera línea de 1,27 cm en los párrafos.
```

### 9.6. Crear una tabla nativa editable
```text
Utiliza la Skill generar-tablas y googleDocs MCP para agregar al final del documento anterior la Tabla 1 con título descriptivo en cursiva que compare SQL y NoSQL en cuatro columnas (Modelo, Esquema, Escalabilidad y Ejemplos), con encabezados en negrita y nota al pie. Conserva todo el contenido previo.
```

### 9.7. Leer y verificar el documento mediante MCP
```text
Ejecuta el workflow verificar-documento sobre el documento anterior usando las herramientas MCP de lectura y entrégame el reporte clasificando elementos verificados, pendientes y no soportados.
```

### 9.8. Generar un informe académico completo
*(También puedes ver plantillas listas en [ejemplos/solicitud-informe.md](ejemplos/solicitud-informe.md), [ejemplos/solicitud-ensayo.md](ejemplos/solicitud-ensayo.md) y [ejemplos/solicitud-monografia.md](ejemplos/solicitud-monografia.md)):*
```text
/generar-informe Elabora un informe académico completo en Google Docs para la materia "Ingeniería de Software II", docente "Ing. Patricia Flores", gestión "II-2026", fecha "14 de diciembre de 2026", con el título "Arquitecturas Limpias y Mantenibilidad en Microservicios". Incluye portada independiente, introducción, objetivo general y 3 específicos, marco teórico con citas APA 7 verificables, tabla comparativa nativa entre Arquitectura Hexagonal y Clean Architecture, conclusiones y referencias con sangría francesa.
```

---

## 10. Solución de errores frecuentes

No atribuyas automáticamente cualquier fallo a un token vencido; identifica el origen exacto según el síntoma (consulta el detalle ampliado en [docs/solucion-problemas.md](docs/solucion-problemas.md)):

- **`401 Unauthorized` / `Unauthorized: rejected by transport`:** El encabezado `Authorization` no se envió, conserva el texto de ejemplo `REEMPLAZAR_CON_ACCESS_TOKEN`, le falta el prefijo `Bearer `, o el token superó su vigencia. Revisa `mcp_config.json` y recarga Antigravity.
- **`invalid_client`:** El `Client ID` o `Client Secret` pegado en OAuth Playground es incorrecto, tiene espacios extra o fue revocado en Google Cloud Console.
- **`redirect_uri_mismatch`:** En tu cliente OAuth de Google Cloud falta registrar exactamente `https://developers.google.com/oauthplayground` en *Authorized redirect URIs*, o el cliente no se creó como *Web application*.
- **`insufficient_scope` (`403 Forbidden`):** Tu token está vigente, pero se generó sin alguno de los *scopes* requeridos (`documents`, `drive.file` o `drive.readonly`), o bien falta habilitar `docs.googleapis.com`, `drive.googleapis.com`, `docsmcp.googleapis.com` o `drivemcp.googleapis.com` en tu proyecto de Google Cloud.
- **Token expirado:** Funcionaba hace menos de una hora y empezó a devolver `401`. Genera un nuevo *Access Token* con el botón *Refresh access token* en OAuth Playground, actualiza tu `mcp_config.json` privado y recarga el IDE.
- **Servidor MCP no detectado:** Error de sintaxis JSON en `mcp_config.json`, edición del archivo incorrecto (`mcp_config.example.json` en vez del archivo activo) o falta ejecutar **Refresh** / `Developer: Reload Window`.
- **Herramientas deshabilitadas:** El servidor aparece registrado pero sus herramientas fueron desmarcadas en el gestor de MCP de Antigravity; actívalas nuevamente.
- **Error de autenticación de Antigravity (`403 access_denied` en navegador):** La pantalla de consentimiento OAuth está en modo *Testing* y tu correo de Google aún no fue agregado en **Audience → Test users**, o intentas usar flujo OAuth directo en una versión que requiere el encabezado `headers` manual.
- **Operaciones no soportadas por las herramientas MCP:** Los servidores MCP oficiales actuales **no generan imágenes de gráficas estadísticas** a partir de datos crudos (solo insertan imágenes desde URLs públicas existentes mediante `insertInlineImage`) ni poseen un comando en la API REST para insertar el campo dinámico autonumérico de **número de página**. Cuando ocurra, no es un fallo de conexión: el asistente te informará con transparencia y aplicará o propondrá la alternativa documentada.

---

## Estructura del repositorio

```text
asistente-academico/
├── .agents/
│   ├── rules/                  # Reglas siempre activas (MCP, APA 7, integridad, seguridad)
│   ├── skills/                 # Skills modulares + comandos /generar-* compatibles
│   └── workflows/              # Flujos procedimentales de 16 pasos
├── configuracion/              # Datos permanentes del estudiante, universidad y formato
├── plantillas/                 # Esquemas Markdown adaptables (portada, informe, ensayo, monografía)
├── ejemplos/                   # Ejemplos listos de prompts para el estudiante
├── docs/                       # Arquitectura, referencia técnica MCP y solución de problemas
├── AGENTS.md                   # Punto de entrada maestro de reglas para Antigravity
├── mcp_config.example.json     # Plantilla documental sin credenciales reales
├── .gitignore                  # Protección contra publicación accidental de secretos
└── README.md                   # Guía integral para el estudiante universitario
```
