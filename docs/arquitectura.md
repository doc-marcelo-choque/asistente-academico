# Arquitectura del Proyecto `asistente-academico`

## 1. Visión general

`asistente-academico` es un sistema modular, portable y reutilizable construido sobre las capacidades nativas de **Google Antigravity IDE** para automatizar la creación, estructuración, aplicación de formato académico (APA 7ª edición e institucional) y verificación de documentos universitarios directamente en **Google Docs** mediante los servidores remotos oficiales del **Model Context Protocol (MCP)** de Google.

El diseño desacopla estrictamente cinco capas:

1. **Capa de Configuración Permanente (`configuracion/*.json`):** Almacena los datos estables del estudiante, de la institución universitaria y los parámetros tipográficos/editoriales sin mezclarlos con credenciales ni con las instrucciones del agente.
2. **Capa de Gobernanza (`AGENTS.md` y `.agents/rules/*.md`):** Impone restricciones permanentes sobre el uso exclusivo de MCP, formato académico, integridad bibliográfica y protección de secretos.
3. **Capa de Capacidades Modulares (`.agents/skills/*/SKILL.md`):** Encapsula el conocimiento procedimental especializado (documentos APA 7, portadas, tablas nativas, gráficas, referencias verificables y auditoría documental).
4. **Capa de Orquestación y Plantillas (`.agents/workflows/*.md` y `plantillas/*.md`):** Define secuencias reproducibles de extremo a extremo para informes, ensayos, monografías y verificaciones.
5. **Capa de Integración Remota MCP (`googleDrive` y `googleDocs`):** Comunica a Antigravity mediante **Streamable HTTP** con `https://drivemcp.googleapis.com/mcp/v1` y `https://docsmcp.googleapis.com/mcp/v1`.

---

## 2. Diagrama de componentes

```mermaid
flowchart TD
    U["Estudiante Universitario<br/>(Solo proporciona datos variables)"] --> AGY["Google Antigravity IDE<br/>(Agente IA)"]

    subgraph Local["Repositorio Local: asistente-academico"]
        CFG["configuracion/<br/>estudiante.json · universidad.json · formato.json"]
        TPL["plantillas/<br/>portada.md · informe.md · ensayo.md · monografia.md"]
        RUL["AGENTS.md + .agents/rules/<br/>uso-mcp · formato-academico · integridad-academica · seguridad"]
        SKL[".agents/skills/<br/>documentos-apa7 · generar-portadas · generar-tablas<br/>generar-graficas · referencias-bibliograficas · verificar-documentos"]
        WFL[".agents/workflows/ + Skills /generar-*<br/>generar-informe · generar-ensayo · generar-monografia · verificar-documento"]
    end

    AGY --> RUL
    AGY --> WFL
    WFL --> SKL
    SKL --> CFG
    SKL --> TPL

    subgraph RemoteMCP["Servidores MCP Oficiales de Google (Streamable HTTP + OAuth 2.0)"]
        DRV["googleDrive MCP<br/>https://drivemcp.googleapis.com/mcp/v1"]
        DOC["googleDocs MCP<br/>https://docsmcp.googleapis.com/mcp/v1"]
    end

    SKL -->|"create_file / copy_file / get_file_metadata"| DRV
    SKL -->|"read_doc / update_doc (batchUpdate)"| DOC
    DRV --> GD["Documento Nativo en Google Docs"]
    DOC --> GD
```

---

## 3. Flujo de ejecución extremo a extremo

```mermaid
sequenceDiagram
    participant E as Estudiante
    participant A as Agente Antigravity
    participant C as configuracion/*.json + plantillas/
    participant D as googleDrive MCP
    participant G as googleDocs MCP

    E->>A: Solicita trabajo académico (datos variables)
    A->>C: Lee estudiante.json, universidad.json, formato.json y plantilla
    A-->>E: Solicita solo campos variables indispensables faltantes (si existen)
    A->>D: create_file (application/vnd.google-apps.document) o copy_file
    D-->>A: Devuelve id y viewUrl del documento
    A->>G: update_doc (A4, márgenes 72 PT, portada y salto de página)
    A->>G: update_doc (secciones, títulos APA 7, párrafos Times New Roman 12 PT, interlineado 200)
    A->>G: update_doc (tablas nativas editables y sección Referencias con sangría francesa)
    A->>G: read_doc (auditoría estructural y de estilos)
    G-->>A: Árbol JSON completo del documento
    A-->>E: Entrega ID, enlace directo y dictamen de verificación
```

---

## 4. Convenciones verificadas de Antigravity IDE y adaptaciones documentadas

Durante la construcción del proyecto se inspeccionaron las guías internas de la instalación actual de Antigravity (`agy-customizations`, `docs/rules.md`, `docs/skills.md`, `docs/mcp_servers.md` y `migrate-workflows`). A continuación se documentan los hallazgos y las decisiones arquitectónicas adoptadas:

### 4.1. Reglas (`.agents/rules/*.md` y `AGENTS.md`)
- **Hallazgo en Antigravity:** El motor de personalizaciones descubre tanto `.agents/rules/*.md` como archivos jerárquicos `AGENTS.md` / `GEMINI.md` en la raíz del proyecto (con un límite de `24 KB` por archivo y un presupuesto agregado de `20 000` tokens para reglas activas). Las reglas con `trigger: model_decision` solo se cargan bajo demanda, mientras que únicamente `trigger: always_on` y los archivos `AGENTS.md` se inyectan de forma incondicional.
- **Adaptación implementada:** Se crearon los cuatro archivos exigidos en `.agents/rules/` (`uso-mcp.md`, `formato-academico.md`, `integridad-academica.md`, `seguridad.md`) incluyendo el bloque YAML `trigger: always_on`, y adicionalmente se incorporó un archivo maestro `AGENTS.md` en la raíz con inclusiones `@[...](.agents/rules/...)` para garantizar su activación permanente en todas las superficies de Antigravity.

### 4.2. Skills (`.agents/skills/<nombre>/SKILL.md`)
- **Hallazgo en Antigravity:** Cada Skill requiere un subdirectorio propio dentro de `.agents/skills/` con un archivo `SKILL.md` encabezado por metadatos YAML obligatorios (`name` en minúsculas con guiones y `description` orientada a decisión semántica). Antigravity aplica *progressive disclosure*: solo carga el nombre y la descripción en el contexto inicial y abre el cuerpo completo de `SKILL.md` cuando la tarea lo requiere.
- **Implementación:** Las seis Skills académicas siguen estrictamente esta convención y mantienen concisión operativa para optimizar la ventana de contexto.

### 4.3. Workflows (`.agents/workflows/*.md` vs. Skills modernas)
- **Hallazgo en Antigravity:** La guía oficial integrada `migrate-workflows` establece que los archivos en `.agents/workflows/*.md` están **deprecados** en versiones recientes de Antigravity y fueron unificados con las Skills (`.agents/skills/<nombre>/SKILL.md`), las cuales otorgan soporte nativo de comandos slash (`/<nombre>`) y descubrimiento semántico.
- **Adaptación implementada:** Para preservar **compatibilidad total con la estructura solicitada del proyecto** sin perder las capacidades modernas del IDE:
  1. Se conservaron los cuatro archivos requeridos en `.agents/workflows/` (`generar-informe.md`, `generar-ensayo.md`, `generar-monografia.md` y `verificar-documento.md`).
  2. Se añadieron sus envoltorios equivalentes en `.agents/skills/` (`generar-informe/SKILL.md`, `generar-ensayo/SKILL.md` y `generar-monografia/SKILL.md`, junto con `verificar-documentos/SKILL.md`) que referencian la fuente única en `.agents/workflows/`, habilitando así comandos directos como `/generar-informe`, `/generar-ensayo` y `/generar-monografia`.

### 4.4. Configuración MCP y encabezados HTTP (`mcp_config.json`)
- **Hallazgo en Antigravity:** Antigravity soporta transporte remoto **Streamable HTTP** mediante la propiedad `serverUrl` (aceptando `headers` estáticos u objetos `oauth`). El bloque `"env"` documentado en `docs/mcp_servers.md` aplica exclusivamente a servidores locales `Stdio` (procesos ejecutados en la máquina) y **no existe documentación oficial que respalde interpolación de variables de entorno dentro de `headers` HTTP**. Por ello, no se inventa sintaxis no soportada y toda configuración activa permanece fuera del repositorio protegida por `.gitignore`.
