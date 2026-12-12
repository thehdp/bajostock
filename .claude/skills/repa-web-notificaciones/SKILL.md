---
name: repa-web-notificaciones
description: "Notificaciones OPCIONALES para webs de Alberto con usuarios que la usan a diario (academias, clubes, apps de uso): campanita, push al celular o compu aunque la app esté cerrada, cartel de bienvenida y panel de envío del admin (a una persona = al instante; a todos = al día siguiente 09:00 Argentina). Usar solo si el proyecto decidió tener notificaciones; NO usar en herramientas sin uso recurrente (por ej. PC Check). Al crearlas, tocarlas o revisarlas."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-notificaciones). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Notificaciones (opcional)

**Es opcional por proyecto.** Se activan solo en webs donde la gente vuelve seguido y tiene sentido avisarle algo: la academia (microcode), el clon y proyectos parecidos. **No** se agregan a herramientas de consulta o de uso puntual (PC Check, buscadores, calculadoras): ahí solo molestan y suman costo y superficie de ataque. Si dudás, preguntale a Alberto antes de armarlas.

Con el sistema apagado el resto del proyecto tiene que andar igual: sin claves de push no se rompe nada, solo no hay push.

Esta guía es la receta completa. El código, las tablas y los ejemplos están en `referencia.md` (misma carpeta). Está escrito para Next.js + Postgres (`pg`) en Vercel; en otro stack se respetan los mismos conceptos y el mismo orden.

## Qué incluye
| Pieza | Para qué | Con la app cerrada |
|---|---|---|
| **Campanita** | Contador de no leídas, últimas avisos y sonido | No |
| **Push web** (service worker) | Aviso del sistema en celular o compu | **Sí** |
| **Pantalla de notificaciones** | Historial y «Configurar avisos» (qué tipos recibe cada uno) | — |
| **Panel de envío** (solo admin) | Mandar avisos a una persona o a todos | Sí |
| **Cartel de bienvenida** | Primer ingreso: llave de acceso, instalar la app, activar avisos | — |
| **Avisos automáticos** (cron diario) | Resúmenes agrupados y envío de los programados | Sí |

## Regla de horarios (NO NEGOCIABLE)
- **A una persona en específico:** sale **al instante**, a cualquier hora, y le llega directo (campanita + push). Es un aviso puntual que el admin decidió mandar; no se demora.
- **A todos (o a un grupo):** **no sale en el momento**. Queda **programado para las 09:00 de Argentina del día siguiente** y lo manda el cron diario. Así no se molesta a nadie de noche ni a destiempo. Aunque el admin lo escriba a las 08:00, sale recién al día siguiente.
- Los avisos automáticos del sistema (resúmenes, recordatorios) también salen por el cron de las 09:05, **agrupados**: una notificación por cuenta y tipo, no una por registro.
- Argentina no tiene horario de verano: 09:00 AR = 12:00 UTC fijo. El cron corre a las `5 12 * * *` UTC (09:05 AR).
- Hora de «mañana»: se calcula con la **fecha de Argentina** (`America/Argentina/Buenos_Aires`), no con la del servidor, que está en UTC. Test obligatorio: un envío a las 22:30 AR (01:30 UTC del día siguiente) tiene que programarse para el día siguiente **argentino**, no para el mismo día.

## Panel de envío (botón nuevo en el menú del admin)
Una pantalla nueva «Notificaciones» (o «Avisos») **solo para admin**, con:
1. **Destino:**
   - **A una persona** — buscador por nombre o email; muestra la lista y se elige una. Sale **ya**.
   - **A todos** — todos los usuarios activos. Queda **programada para mañana 09:00**.
   - *(Opcional por proyecto)* **A un grupo**: por ejemplo «solo alumnos» o «solo el equipo/socios». También programada para mañana 09:00.
2. **Título** (máx. 80) y **mensaje** (máx. 280).
3. **Link interno opcional**: solo rutas internas del propio sitio; validado en el servidor (empieza con `/`, sin `//`, sin `..`, sin saltos de línea, máx. 200).
4. **Casilla de confirmación** obligatoria y, antes de enviar, un resumen claro: «Se va a mandar a **N personas** **ahora**» o «… **mañana a las 09:00**».
5. **Lista de programadas**: lo que está esperando salir, con botón **Cancelar** (solo mientras no salió). Y un **historial** de lo enviado (fecha, destino, cantidad, quién lo mandó).
6. Si el destino «a una persona» no tiene ninguna persona elegida, o el mensaje está vacío: error y no manda nada.

Detalles de seguridad del panel:
- Solo admin: se chequea **en el servidor** (rol real de la sesión), no escondiendo el botón.
- Toda la acción con **token anti-CSRF / Origin** como el resto del panel y límite de envíos por minuto.
- Se **registra en la auditoría** (quién, a quién/cuántos, cuándo; no el texto completo si es largo).
- El texto se muestra siempre **escapado** (nunca HTML) en la campanita y en el push.
- No existe «a todos ahora»: no se agrega nunca un atajo para saltear la regla de las 9:00. Si hay una urgencia real, se manda **por persona** o se habla por WhatsApp.

## Cómo se programa «a todos»
- Tabla `notificaciones_programadas` (ver `referencia.md`): destino, título, mensaje, link, `enviar_desde` (instante UTC equivalente a las 09:00 AR del día siguiente), `enviada_at`, `cancelada_at`, `creada_por`.
- El cron de las 09:05 AR toma lo que tiene `enviar_desde <= now()` y no está enviado ni cancelado. **Reserva primero** (`update … set enviada_at = now() where … returning`) y recién después manda: si el cron corre dos veces, la segunda no repite.
- Si el cron falla un día, lo programado sale al siguiente (porque `enviar_desde` ya pasó). No se pierde ni se duplica.
- **Vercel Hobby solo permite crons diarios**: alcanza para esto. El cron se protege con `CRON_SECRET` y `timingSafeEqual` (comparar largos primero).

## Reglas de la parte técnica
- **Claves solo en variables de entorno**: `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `VAPID_SUBJECT`, `CRON_SECRET`. Nunca en el repo, ni en chats. Las claves VAPID las genera Alberto una vez (`npx web-push generate-vapid-keys`) y las carga él; **no las pidas ni las pegues**. Una clave distinta por proyecto.
- **Sin claves VAPID el push queda apagado** y la campanita sigue andando. Se puede desplegar el código antes de tener las claves.
- `notify()` **nunca corta lo que lo dispara**: si falla, escribe en el log y sigue.
- El `shop_id`/cuenta sale **de la sesión o del registro**, nunca de un parámetro del navegador.
- Las preferencias del usuario (`notif_off`) se respetan en campanita **y** en push. Un aviso individual del admin respeta la preferencia del tipo `aviso`.
- Suscripciones muertas (404/410) se borran solas; tope de 5 dispositivos por usuario.
- Polling de la campanita cada 45 s **solo con la pestaña visible**, una consulta compartida entre pestañas.
- Endpoints de campanita y push **requieren sesión** y responden `Cache-Control: private, no-store`.
- Limpieza periódica: notificaciones de más de 90 días y programadas ya enviadas de más de 90 días.
- **iPhone:** el push solo funciona con la app **instalada** en la pantalla de inicio; hay que mostrar esa instrucción.
- Al tocar un aviso con la sesión vencida: `/login?volver=<ruta>` con `safeVolver` (solo rutas internas). Con test.
- La campanita, el panel y el cartel siguen `repa-interfaz` (botones con esquinas de 6 a 8 px, separados, 44 px de alto en celular) y `repa-web-celular`.
- Si el proyecto tiene **modo mantenimiento** (`repa-web-mantenimiento`): el envío y el cron quedan **pausados** mientras esté prendido, y los programados salen cuando se apaga.

## Para activarlo en un proyecto
1. Preguntar a Alberto si ese proyecto lleva notificaciones (por defecto, **no**).
2. Tablas y columnas de `referencia.md` §1 (todas idempotentes).
3. `npm i web-push`; Alberto genera las claves y las carga en Vercel; redeploy.
4. `notifications` + `push` + las dos APIs + preferencias.
5. Campanita en la navegación (celular y PC), `sw.js`, manifiesto, íconos, `PushToggle`.
6. Cartel de bienvenida (un solo uso por usuario) y aviso único a los usuarios que ya existían.
7. **Panel de envío** del admin con las dos modalidades y la lista de programadas.
8. Cron de las 09:05 AR con `CRON_SECRET`.
9. Llamar a `notify()` en los eventos del negocio que interesen (inscripción, vencimiento, mensaje nuevo, etc.), sin inundar.
10. Anotar en el `CLAUDE.md` del proyecto: «Tiene notificaciones (ver guía `repa-web-notificaciones`)».

## Pruebas obligatorias (cada falla se vuelve un test)
- Envío a una persona: aparece en su campanita **al instante** y sale el push; a otra persona **no** le llega nada.
- Envío a todos: **no** sale ahora; queda en «programadas» con `enviar_desde` = mañana 09:00 AR; el cron lo manda una sola vez (correrlo dos veces seguidas: la segunda no manda nada).
- Cálculo de «mañana» a las 22:30 AR, a las 00:10 AR y a las 08:59 AR: siempre el día siguiente argentino.
- Cancelar una programada antes de que salga: el cron no la manda.
- Un usuario que no es admin no puede abrir el panel ni llamar a la acción (403/404 en servidor).
- Una cuenta no ve ni recibe nada de otra cuenta.
- Link externo (`https://…`, `//…`, `javascript:`) en un aviso: rechazado.
- Texto con `<script>` o HTML: se muestra como texto, no se ejecuta.
- Sesión vencida → campanita muestra «!»; tocar un aviso lleva al login y vuelve a la pantalla; `?volver=` externo cae en la pantalla principal.
- Usuario que apagó un tipo: no recibe ni campanita ni push de ese tipo.
- Sin claves VAPID: el sitio anda, la campanita anda, el botón dice que push no está habilitado.
- Revisión visual de botones (`revision-visual.md` de `repa-interfaz`) sobre la campanita, el panel de envío y el cartel.

## Errores típicos al copiarlo
1. Calcular «mañana 09:00» con la hora del servidor (UTC) en vez de la de Argentina: el aviso sale a destiempo o el mismo día.
2. Dejar un «enviar a todos ahora» «por las dudas»: rompe la regla de no molestar.
3. Mandar primero y reservar después: si el cron corre dos veces, se duplica.
4. Esconder el botón al no-admin pero no chequear en el servidor.
5. Armar una notificación por registro (50 avisos de golpe) en vez de una agrupada.
6. No borrar suscripciones muertas ni limpiar la tabla: crece sin parar.
7. Activarlo en proyectos que no lo necesitan.
8. Guardar las claves VAPID en el repo o pegarlas en un chat.
