---
name: repa-web-webmcp
description: "Cómo preparar las webs de Alberto para agentes de IA con WebMCP (navigator.modelContext): herramientas, seguridad y detección de soporte. Usar al diseñar las acciones principales de una web o al agregar WebMCP."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-webmcp). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Preparado para agentes de IA (WebMCP)

- WebMCP es el estándar nuevo (W3C, impulsado por Chrome y Microsoft) para que una web les ofrezca sus acciones a los agentes de IA como herramientas (`navigator.modelContext.registerTool`). Todavía está en prueba en Chrome: se agrega como mejora, y si el navegador no lo tiene, la web anda igual.
- Las acciones principales (buscar, consultar compatibilidad o precio, cargar un pedido, inscribirse) se escriben como funciones claras con entradas y salidas definidas, compartidas entre la pantalla y las herramientas.
- Antes de registrar herramientas, detectá si el navegador lo soporta (`'modelContext' in navigator`). Cada herramienta con nombre, descripción clara y esquema de entrada.
- Las herramientas usan las mismas APIs del servidor, con la misma sesión, permisos, validación y límites que la pantalla. Nunca una puerta trasera.
- Lo que cambia datos o cobra pide confirmación de la persona. Nada del panel de administración se expone como herramienta pública.
- Formularios con etiquetas, `name` y descripciones claras: sirven a la forma declarativa de WebMCP y a la accesibilidad.
- La especificación cambia seguido: al implementar, verificá la versión vigente.
