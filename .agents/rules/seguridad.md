---
trigger: always_on
description: Políticas de protección de credenciales OAuth, tokens de acceso, archivos privados y configuración del IDE.
---

# Regla: Seguridad de Credenciales y Configuración

El manejo seguro de secretos y configuraciones de autenticación tiene prioridad absoluta sobre cualquier tarea funcional.

## 1. Manejo prohibido de tokens y secretos en conversación

- **Nunca solicitar** Access Tokens (`ya29...`), Refresh Tokens, `client_secret`, claves API ni contraseñas a través del chat.
- **Nunca imprimir, transcribir, resumir ni exponer** tokens, encabezados `Authorization` o secretos de cliente en mensajes de chat, artefactos, plantillas o documentos de Google Docs.

## 2. Protección del repositorio y control de versiones

- **Prohibido guardar tokens o credenciales reales** dentro de archivos versionados del repositorio (`configuracion/estudiante.json`, `configuracion/universidad.json`, `configuracion/formato.json`, `mcp_config.example.json`, Skills, Rules, Workflows o documentación).
- **Prohibido enviar credenciales a GitHub** o incluir archivos de configuración privada en operaciones de Git.
- Los archivos compartidos como `mcp_config.example.json` deben contener **exclusivamente marcadores de ejemplo** (`REEMPLAZAR_CON_ACCESS_TOKEN`), nunca valores reales ni configuraciones activas.

## 3. Respeto a archivos privados y configuración global

- **No leer archivos privados de autenticación** (`mcp_config.json` activo, `mcp_oauth_tokens.json`, archivos `client_secret*.json`, `.env` o almacenes de credenciales del usuario) sin autorización explícita y puntual del usuario.
- **No modificar automáticamente la configuración global de Antigravity IDE** (`~/.gemini/config/mcp_config.json` u otros archivos fuera del proyecto) sin instrucción y autorización expresa del usuario.

## 4. Respuesta ante exposición accidental

- Si el usuario pega accidentalmente un token o `client_secret` en el chat o en un archivo rastreado del proyecto, advertirle de inmediato sin repetir el valor secreto y recomendar revocar la credencial en Google Cloud Console o en `https://myaccount.google.com/connections`.
