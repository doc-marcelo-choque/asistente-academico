---
description: Flujo de trabajo para redactar y formatear un ensayo académico argumentativo en Google Docs mediante MCP.
---

# Workflow: Generar Ensayo Académico

Adapta el flujo documental universitario a la estructura retórica y argumentativa de un ensayo académico en Google Docs empleando exclusivamente `googleDrive` MCP y `googleDocs` MCP.

## Procedimiento paso a paso

1. **Interpretar la solicitud:** Analizar la pregunta problematizadora, el enfoque temático, la postura académica del estudiante (si ya la definió), la extensión solicitada y las pautas del docente.
2. **Recuperar los datos permanentes:** Leer `configuracion/estudiante.json`, `configuracion/universidad.json`, `configuracion/formato.json` y `plantillas/ensayo.md`.
3. **Identificar los datos variables faltantes:** Verificar si faltan materia, título del ensayo, docente, fecha de presentación, gestión académica o lineamientos sobre la tesis central.
4. **Solicitar únicamente información indispensable:** Consultar en un solo mensaje breve los datos faltantes sin pedir información ya contenida en los JSON.
5. **Verificar la disponibilidad de los MCP:** Confirmar la operatividad de `googleDrive` y `googleDocs`; ante cualquier fallo de autorización, detener la ejecución e informar el error original.
6. **Planificar la estructura argumentativa:** Diseñar el hilo conductor conforme a `plantillas/ensayo.md`: Portada, Introducción contextualizadora, Tesis o postura explícita, Desarrollo argumentativo articulado en ejes temáticos, Discusión / contraargumentación crítica, Conclusión sintética y Referencias bibliográficas.
7. **Crear el documento mediante Google Drive MCP:** Crear el archivo nativo con `googleDrive` → `create_file` (`application/vnd.google-apps.document`) o copiar la plantilla institucional con `copy_file` si está configurada.
8. **Generar la portada:** Aplicar `generar-portadas` en página independiente (`insertPageBreak`).
9. **Redactar las secciones del ensayo:** Insertar mediante `googleDocs` → `update_doc` una prosa cohesiva y fluida donde la introducción desemboque claramente en la tesis, el desarrollo sustente cada argumento con evidencia teórica, la discusión contraste perspectivas y la conclusión retome la tesis sin introducir argumentos nuevos.
10. **Aplicar formato académico:** Configurar hoja A4 (`595.28 × 841.89 PT`), márgenes de `2,54 cm` (`72 PT`), `Times New Roman` `12 PT`, interlineado doble (`200`), títulos APA 7 y sangría de primera línea de `1,27 cm` (`36 PT`) en cada párrafo argumentativo.
11. **Insertar tablas (si aplica):** Solo cuando el argumento requiera sintetizar evidencia comparativa, aplicar `generar-tablas`.
12. **Insertar gráficas cuando exista soporte (si aplica):** Si el ensayo incorpora evidencia estadística visual, aplicar `generar-graficas` respetando las restricciones de soporte MCP.
13. **Incorporar citaciones y referencias:** Aplicar `referencias-bibliograficas` garantizando citas narrativas y parentéticas verificables integradas en el discurso y sección **Referencias** con sangría francesa (`1,27 cm`).
14. **Leer nuevamente el documento:** Invocar `googleDocs` → `read_doc` para inspeccionar el documento completo.
15. **Validar el resultado:** Ejecutar `verificar-documentos` para auditar cohesión estructural, formato APA 7, correspondencia cita-referencia y clasificar elementos verificados, pendientes y no soportados.
16. **Entregar el enlace final:** Devolver el `documentId`, el enlace clicable de Google Docs y las recomendaciones de revisión crítica previa a la entrega.
