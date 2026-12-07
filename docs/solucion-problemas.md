# Guía de Diagnóstico y Solución de Problemas

No todos los fallos al trabajar con MCP provienen de un token vencido. Esta guía permite identificar la **causa exacta** de cada error según el mensaje devuelto por Google Cloud, OAuth Playground o Google Antigravity IDE.

---

## 1. Errores de autenticación y permisos OAuth

### 1.1. `401 Unauthorized` / `Unauthorized: rejected by transport`
- **Síntoma:** Al invocar `read_doc`, `create_file` o `list_recent_files`, la llamada MCP falla inmediatamente en la capa de transporte HTTP.
- **Causas posibles (verificar en orden):**
  1. **Marcador sin reemplazar:** El encabezado `Authorization` aún contiene `Bearer REEMPLAZAR_CON_ACCESS_TOKEN` o le falta el prefijo `Bearer ` (con espacio).
  2. **Access Token expirado:** El token `ya29....` superó su tiempo de vida (~60 minutos).
  3. **OAuth configurado sin sesión iniciada:** Se colocó un bloque `oauth` en `mcp_config.json`, pero la versión o vista del IDE no completó el flujo interactivo de autorización ni guardó tokens en el almacén local.
  4. **Ventana sin recargar:** Se actualizó `mcp_config.json`, pero no se presionó **Refresh** en *Manage MCP Servers* ni se ejecutó `Developer: Reload Window`.
- **Solución:** Genera o renueva un `Access Token` vigente en OAuth Playground, verifica el formato `"Authorization": "Bearer ya29...."` en tu archivo privado `mcp_config.json` y recarga Antigravity.

### 1.2. `invalid_client` (en OAuth Playground o navegador)
- **Causa real:** El `Client ID` o el `Client Secret` introducido en el engranaje de OAuth Playground contiene espacios adicionales al inicio/final, está truncado, pertenece a otro proyecto o fue eliminado/regenerado en Google Cloud Console.
- **Solución:** Ve a `Google Cloud Console > APIs & Services > Credentials`, copia nuevamente ambos valores exactos sin espacios y pégalos en OAuth Playground.

### 1.3. `redirect_uri_mismatch` (Error 400 en el login de Google)
- **Causa real:** El cliente OAuth 2.0 creado en Google Cloud no es de tipo **Aplicación web** (*Web application*) o no tiene registrada exactamente la URI de redirección de la herramienta que inicia el flujo.
- **Solución:** Edita tu cliente OAuth en Google Cloud Console y agrega en **Authorized redirect URIs**:
  ```text
  https://developers.google.com/oauthplayground
  ```
  *(Sin barra diagonal `/` extra si OAuth Playground envía la URI sin barra, o registra ambas variantes si tu navegador redirige con barra; Google distingue caracteres exactos).* Guarda y espera 1–2 minutos a que propague.

### 1.4. `Error 403: access_denied` (La aplicación está en modo de prueba)
- **Causa real:** En `Google Auth Platform > Audience` (pantalla de consentimiento OAuth), la aplicación externa está en estado **Testing** y la cuenta de Google con la que intentas iniciar sesión no figura en la lista de **Test users**.
- **Solución:** Agrega tu correo electrónico exacto de Google en la sección **Test users** del proyecto en Google Cloud Console.

### 1.5. `403 Forbidden` / `insufficient_scope` / `Request had insufficient authentication scopes`
- **Causa real:** El token **sí es válido y no ha expirado**, pero fue emitido sin alguno de los permisos requeridos para la operación concreta, o falta habilitar una de las APIs en Google Cloud.
- **Cómo distinguirlos:**
  - Si el mensaje menciona `insufficient authentication scopes`: faltó autorizar `https://www.googleapis.com/auth/documents` (para editar Docs) o `https://www.googleapis.com/auth/drive.file` / `https://www.googleapis.com/auth/drive` (para crear o acceder a archivos previos en Drive).
  - Si menciona `SERVICE_DISABLED` o `API has not been used in project`: falta habilitar **Google Docs API**, **Google Drive API**, **Google Docs MCP API** (`docsmcp.googleapis.com`) o **Google Drive MCP API** (`drivemcp.googleapis.com`) en `APIs & Services > Library`.
  - Nota importante sobre `drive.file` vs `drive`: Con `drive.file` puedes crear documentos nuevos y editarlos, pero si pides modificar o copiar un documento antiguo creado fuera de esa aplicación OAuth, Drive puede rechazar el acceso a menos que autorices `drive.readonly` (lectura) o `drive` (cuando sea estrictamente indispensable).

---

## 2. Problemas de configuración en Antigravity IDE

### 2.1. Servidor MCP no detectado
- **Causas posibles:**
  1. Se editó `mcp_config.example.json` en lugar del archivo activo que realmente lee Antigravity (verifica la ruta exacta desde `Manage MCP Servers > View raw config` o `.agents/mcp_config.json`).
  2. Error de sintaxis JSON (coma sobrante al final de un objeto, comillas curvas o llaves sin cerrar).
  3. Uso de una clave no reconocida para transporte HTTP remoto en versiones que exigen `serverUrl`.
- **Solución:** Valida la sintaxis JSON, confirma que usas `"serverUrl"` apuntando a `https://docsmcp.googleapis.com/mcp/v1` y `https://drivemcp.googleapis.com/mcp/v1`, guarda y ejecuta `Developer: Reload Window`.

### 2.2. Herramientas deshabilitadas en el IDE
- **Síntoma:** El servidor aparece conectado, pero el agente indica que no tiene disponibles `create_file`, `read_doc` o `update_doc`.
- **Causa real:** El servidor MCP o sus herramientas individuales fueron desactivados manualmente en el panel de servidores MCP / personalizaciones del IDE.
- **Solución:** Abre la gestión de servidores MCP en Antigravity, verifica que `googleDrive` y `googleDocs` estén habilitados (*Enabled*) y pulsa **Refresh**.

---

## 3. Errores de ejecución y limitaciones de la API MCP

### 3.1. `400 Bad Request` en `googleDocs` → `update_doc` (índices o rangos inválidos)
- **Causas frecuentes:**
  - Intentar insertar o dar estilo en `index: 0` o `startIndex: 0` (el índice `0` es el salto de sección inicial; siempre debe iniciarse en `1`).
  - Rango `endIndex` mayor a la longitud actual del documento por no haber insertado en orden inverso (mayor a menor).
  - Intentar pasar una URL privada de Google Drive o una ruta local de archivo en `insertInlineImage.uri` (solo acepta URLs HTTP/HTTPS públicas de hasta `2 kB`).
- **Solución:** El agente debe ejecutar primero `read_doc` para consultar los `startIndex` y `endIndex` reales antes de construir el siguiente lote de `update_doc`.

### 3.2. Operaciones no soportadas por los MCP actuales
- **Gráficas estadísticas desde datos crudos:** Los MCP oficiales de Drive y Docs no generan archivos de imagen ni gráficos de Sheets. No es un error de conexión ni de permisos: el asistente debe informar la limitación y aplicar la tabla nativa + marcador o insertar desde una URL pública provista por el estudiante.
- **Numeración dinámica de páginas (`PAGE_NUMBER`):** No existe operación en `documents.batchUpdate` para insertar el campo dinámico autonumérico; puede heredarse desde una plantilla institucional (`copy_file`) o agregarse manualmente en Google Docs (`Insertar > Números de página`).
