---
name: regla
description: "Proponer una regla nueva para todos los proyectos de Alberto (va como issue a MasterRepos), o guardar una regla propia de este proyecto. Usar cuando Alberto escribe /regla o acepta mandar una corrección como regla general."
argument-hint: <la regla, con tus palabras>
---
<!-- GENERADO POR MasterRepos (reglas/skills/general/regla). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->


Alberto quiere proponer esta regla: $ARGUMENTS

1. Redactala clara y corta, con este formato:
   - **Regla:** qué hacer o no hacer.
   - **Por qué:** qué problema hubo o qué se corrigió (sacalo de esta conversación si no lo dijo).
   - **Sección:** forma de trabajar | código | UI | seguridad | arranque.
   - **Alcance:** GENERAL (sirve para cualquier proyecto) o ESPECÍFICA (solo este proyecto).
   - **Origen:** nombre de este repo.
   Nunca incluyas claves, tokens, URLs privadas ni datos de clientes.
2. Mostrásela y esperá que la confirme.
3. Si es ESPECÍFICA: agregala a la sección "Reglas propias" del CLAUDE.md de este proyecto y listo.
4. Si es GENERAL: creá el issue en MasterRepos:
   `gh issue create -R thehdp/MasterRepos --label regla-nueva --title "Regla: <resumen corto>" --body "<la regla con el formato>"`
   Si `gh` no está instalado o falla, no insistas: dale el texto listo para copiar y este link para pegarlo:
   https://github.com/thehdp/MasterRepos/issues/new?labels=regla-nueva
   No la agregues al CLAUDE.md de este proyecto: le va a llegar sola cuando se apruebe.
