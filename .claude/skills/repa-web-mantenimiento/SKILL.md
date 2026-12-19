---
name: repa-web-mantenimiento
description: "Modo mantenimiento de las webs de Alberto con acceso del equipo: cartel para el público (503), 5 toques al logo para loguearse, enlace secreto con cookie de 12 horas, middleware que deja pasar solo al personal real. Usar al crear o tocar el modo mantenimiento, el cartel de 'volvemos pronto', o al planear un cambio grande que requiera cerrar el sitio un rato."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-mantenimiento). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Modo mantenimiento con acceso del equipo

Cuando el modo está prendido, **todo el público ve un cartel** y no puede usar nada. El equipo sigue entrando por **dos caminos**, sin que nadie más lo note. Ninguno reemplaza el login real: los dos terminan en que el servidor reconoce que esa persona (o ese navegador) tiene permiso para pasar.

Vale para las webs con login y panel de administración. Tiene su propia pestaña "Mantenimiento" en el panel.

## Estado y enlace secreto
- El estado vive en la **base** (tabla de configuración), nunca en memoria: `activo`, `titulo`, `mensaje`, `vuelve` (cuándo vuelve), `whatsapp` (si muestra el botón), `token` y `desde`.
- El `token` se genera al azar (24 bytes en hexadecimal) la primera vez que se guarda la configuración. El botón **"Generar enlace nuevo"** del panel genera otro.
- El panel arma el enlace `https://<sitio>/api/mantenimiento/entrar?clave=<token>` y me deja copiarlo o mandármelo por WhatsApp **antes** de prender el modo. Es una decisión mía, no automática: el panel me lo pide antes de confirmar, para que no me quede afuera yo mismo.

## El cartel
- Lo ve cualquier visitante en cualquier página: logo, título, mensaje, cuándo vuelve y, si está activado, el botón de WhatsApp. Las páginas responden **503** y la API responde **503 en JSON** (ni 200 ni 404).
- **Camino 1: 5 toques al logo.** Solo cuentan los toques de los últimos 3 segundos. A los 5, aparece ahí mismo un **login normal** (email, contraseña y 2FA si corresponde). Llama al **mismo endpoint de login de siempre**, sin nada especial. Al terminar, recarga la página completa (`window.location.href = "/"`) para que el middleware vea la sesión nueva.
- **Camino 2: enlace secreto.** `GET /api/mantenimiento/entrar?clave=<token>` compara el token; si es correcto, pone una cookie de **12 horas** y redirige al login, para que entre además con su cuenta real. Si es incorrecto, vuelve al cartel sin decir nada y anota el intento. Límite de intentos por IP.
- **La cookie** no guarda el token: guarda `vence.firma`, donde `firma = HMAC-SHA256(token, "mant:" + vence)` (primeros 40 caracteres). Así, **regenerar el enlace** cambia el token y todas las cookies viejas dejan de valer solas. Va con `httpOnly`, `secure`, `path=/` y `SameSite=Lax` (no Strict, porque el enlace se abre desde WhatsApp, que es otro sitio).

## El middleware (corre en todo pedido)
Orden de decisión:
1. Modo apagado → pasa (nadie nota nada). El estado se guarda en caché unos **4 segundos**: lo bastante para no pegarle a la base en cada pedido y lo bastante corto para que el cartel desaparezca enseguida al apagar.
2. Ruta libre → pasa.
3. Cookie del enlace secreto válida y vigente → pasa.
4. Sesión real de alguien **del equipo** → pasa.
5. Cualquier otro caso → cartel (503) o JSON 503.

- **Rutas siempre libres:** la propia pantalla de mantenimiento y sus archivos públicos (el logo), login, logout, 2FA, el login con Google, los **webhooks de pago** (para no perder un cobro en curso; ver `repa-web-cobros`) y **cualquier API que use un programa o servicio externo** (por ejemplo la validación de licencias).
- **"Del equipo" se decide con la sesión real** (quién es y qué rol tiene): admin, o alguien con permisos del panel. **No alcanza con que exista una cookie de sesión**: si solo se chequea que haya sesión, cualquier usuario común logueado se salta el mantenimiento. Un instructor sin permisos de panel no cuenta, a propósito (se ajusta por proyecto).
- Si ya estaba logueado como equipo antes de prender el modo, no pasa nada: sigue viendo el sitio normal.

## Cuidados de seguridad (corregidos respecto del ejemplo original)
- **Comparar con `crypto.timingSafeEqual` después de verificar que los largos coinciden, y que la cookie tenga el formato `vence.firma`.** Si no, una cookie mal formada hace que tire error y se vea un 500 en vez de un "no pasa".
- **El token va en la dirección, así que se trata como secreto.** Apenas se usa, se redirige (303) para que no quede en la barra del navegador; la query string **no se guarda en los logs**; la cookie lleva solo la firma; vence a las 12 horas; y si el enlace se filtra, se genera uno nuevo y todo lo anterior deja de valer. No se pega en chats ni en el repo.
- La cookie lleva vencimiento **y firma**: sin la firma, alguien podría fabricar una cookie válida sabiendo el formato.

## Por qué las dos formas
- **5 toques + login:** sirve si tengo mi usuario y contraseña a mano.
- **Enlace secreto:** red de emergencia si no puedo loguearme (olvidé la clave, el 2FA no anda). Entro igual y arreglo lo que haga falta, sin quedarme afuera de mi propio sitio.

## Pruebas obligatorias (cada falla se vuelve un test)
- Apagado: nadie ve el cartel. Encendido: el visitante ve el cartel con 503, y la API da 503 en JSON.
- Usuario común logueado: ve el cartel. Admin o personal logueado: pasa.
- Cookie vencida, mal firmada, sin firma o con formato roto: no pasa y no da error 500.
- Regenerar el enlace invalida las cookies viejas.
- Clave incorrecta: vuelve al cartel y cuenta el intento. Pasados los intentos de una IP, se frena.
- Login, 2FA, webhooks de pago y la API de licencias siguen funcionando con el modo prendido.
- Al apagar el modo, el cartel desaparece en pocos segundos.

## Errores típicos al copiarlo
1. El middleware chequea "hay sesión" en vez de "la sesión es del equipo".
2. El enlace no vence, o vence sin firma (`?clave=X&hasta=mañana` sin HMAC).
3. Comparar el token con `===` en vez de tiempo constante.
4. Rutas libres mal elegidas: sin dejar pasar login, 2FA o webhooks me quedo afuera, o se pierde un pago.
5. Caché del estado demasiado larga: al apagar, la gente sigue viendo el cartel varios minutos.
