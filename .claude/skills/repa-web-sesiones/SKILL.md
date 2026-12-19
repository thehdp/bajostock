---
name: repa-web-sesiones
description: "Sesiones y dispositivos de confianza en las webs de Alberto con login: en un dispositivo conocido la sesión se mantiene iniciada; en uno desconocido se cierra a los 30 minutos sin uso (configurable por la persona a más tiempo); al entrar desde una máquina nueva se pregunta «¿Dispositivo de confianza?»; pantalla que muestra la regla y los dispositivos. Usar al crear o tocar el login, la sesión, «mantener sesión iniciada», el cierre por inactividad o la pantalla de seguridad de la cuenta."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-sesiones). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Sesiones y dispositivos de confianza

## La regla (en una frase)
**Dispositivo conocido → la sesión se mantiene iniciada. Dispositivo desconocido → se cierra a los 30 minutos sin usar** (la persona puede cambiar ese tiempo a más). Al entrar desde una máquina nueva se pregunta: **«¿Es un dispositivo de confianza?»**.

## Cómo funciona
1. **Entrás** (contraseña, llave de acceso, y el 2FA si corresponde). Es lo de siempre.
2. **Si el aparato no es conocido para esa cuenta**, antes de seguir aparece la pregunta, con la regla explicada en palabras simples:
   > **¿Es un dispositivo de confianza?**
   > Si es tuyo (tu celular, tu compu), tocá **Sí, confiar** y no te pedimos entrar de nuevo.
   > Si es una compu compartida o del mostrador, tocá **No, es de otra persona**: la sesión se cierra sola a los **30 minutos** sin usar.
   > Lo podés cambiar cuando quieras en *Mi cuenta → Seguridad*.
   - El botón destacado y con el foco es **«No, es de otra persona»** (lo seguro). Nunca viene tildado «confiar» de antemano.
   - Si la persona cierra la pregunta sin elegir, vale **No**.
3. **Sí, confiar:** el aparato queda registrado y la **sesión se mantiene iniciada** mientras lo uses (se renueva con el uso). Sin usarlo durante **30 días** deja de ser de confianza y pide entrar de nuevo; tope absoluto de **90 días** aunque se use todos los días.
4. **No:** la sesión se cierra a los **30 minutos sin actividad** (sin tocar nada). Con actividad, sigue.
5. **Dos minutos antes de cerrar**, un aviso emergente (ver `repa-interfaz`) dice «Tu sesión se cierra en 2 minutos · **Seguir conectado**». Si vence, vuelve al login con `?volver=` (solo rutas internas) y **la pantalla en la que estaba conserva su estado** (regla «Volver atrás conserva el estado»): lo escrito en un formulario no se pierde sin avisar.

## El tiempo se puede cambiar
En **Mi cuenta → Seguridad** la persona elige el tiempo de inactividad **para los aparatos que no son de confianza**: **30 min (por defecto)**, 1 h, 2 h, 4 h u 8 h. No existe «para siempre» en aparatos desconocidos.
- **Tope por rol:** cuentas con acceso al panel de administración, **máximo 2 h** en aparatos desconocidos (los de confianza siguen la regla normal). Se configura por proyecto, pero el tope de admin no se saca.
- El cambio vale **desde el próximo pedido**, no hace falta salir y entrar.

## Pantalla «Seguridad y sesiones» (muestra la regla)
Una pantalla en la cuenta de **cada persona**, en español simple, con:
1. **La regla explicada** en un recuadro, con el valor actual: «Si entrás desde un aparato que no es de confianza, cerramos tu sesión a los **30 minutos** sin usar».
2. **El selector del tiempo** (30 min / 1 h / 2 h / 4 h / 8 h), con aviso emergente «Se guardó correctamente».
3. **Mis dispositivos de confianza:** lista con nombre claro («Chrome en Windows», «Safari en iPhone»), **cuándo se usó por última vez** y cuándo se agregó, marcando «Este aparato». Cada uno con **Quitar** (confirma antes; cierra su sesión) y un botón **«Cerrar sesión en todos los aparatos»**.
4. **Marcar o desmarcar este aparato** como de confianza.
No se guarda ni se muestra la dirección IP exacta; el nombre sale del navegador, sin datos personales.

## Cómo se arma (lo que no se negocia)
- **La confianza la decide el servidor.** Al confiar, se genera un token al azar (256 bits) que viaja en una cookie propia (`__Host-`, `HttpOnly`, `Secure`, `SameSite=Lax`, ruta `/`). En la base se guarda **solo el hash** del token, con la persona, el nombre del aparato, la fecha de alta, el último uso y el vencimiento. Un «flag» en el navegador, `localStorage` o el valor de la cookie sin respaldo en la base **no vale nada**.
- **El cierre por inactividad también lo decide el servidor**, con la hora de la última actividad guardada en la sesión (no solo con la duración de la cookie). La actividad se anota como mucho una vez por minuto, para no escribir en la base en cada pedido.
- El token **rota** en cada renovación; el viejo deja de servir. Se compara en tiempo constante.
- **Se revocan todos los dispositivos de confianza** (y se cierran las sesiones) al **cambiar la contraseña**, **desactivar el 2FA** o **quitar una llave de acceso**, y cuando la persona toca «Cerrar sesión en todos». Al **cerrar sesión** normalmente, ese aparato **deja de ser de confianza solo si la persona lo elige** (casilla «Olvidar este aparato»).
- **Acciones sensibles piden confirmar de nuevo**, aun en un aparato de confianza. Lo que **deja un acceso duradero** (marcar un aparato como de confianza, registrar una llave, vincular Google, cambiar la contraseña o el 2FA) exige haber ingresado en los **últimos 15 minutos** (`repa-web-seguridad`); las acciones destructivas o con plata del panel, en los últimos 30. Es el mismo patrón de `repa-web-panel`.
- **Cuenta nueva o primer ingreso con contraseña provisoria:** no se ofrece confianza hasta cambiarla.
- Con **el modo mantenimiento** (`repa-web-mantenimiento`) la regla no cambia: el equipo se decide por la sesión real.
- La pregunta de confianza **se hace una vez por aparato**, no en cada ingreso. Si la cookie de confianza falta o venció, el aparato es «nuevo» otra vez.
- No pasar datos personales ni tokens por la URL; la pregunta es una pantalla propia o un cuadro sobre el login, con el mismo `CSRF` que el resto.

## Pruebas obligatorias (cada falla se vuelve un test)
- Aparato nuevo: tras entrar aparece la pregunta; sin elegir, vale «No».
- «Sí»: se registra el aparato, la sesión sigue después de 30 min sin uso y también al volver al día siguiente.
- «No»: a los 30 min sin actividad la sesión cae (el servidor responde 401 aunque la cookie exista); con actividad, no cae.
- Cambiar el tiempo a 2 h: a los 31 min sigue; a las 2 h cae. Una cuenta de admin no puede pasar de 2 h.
- Cookie de confianza falsa, de otra cuenta, vencida o con el hash borrado: se trata como aparato nuevo, nunca como de confianza.
- Cambiar la contraseña, desactivar el 2FA o «Cerrar sesión en todos»: todos los aparatos de confianza dejan de serlo y las sesiones caen.
- Quitar un dispositivo desde la lista: esa sesión cae en el próximo pedido.
- El aviso de «se cierra en 2 minutos» aparece, «Seguir conectado» renueva, y al vencer vuelve al login con `?volver=` interno.
- Acción sensible tras más de 30 min desde el ingreso (15 min si deja un acceso duradero): pide confirmar de nuevo.
- Ninguna respuesta ni log contiene el token, solo su hash.
- Se ve completa en 320 y 1440 px, con botones de 44 px.

## Errores típicos al copiarlo
1. Guardar «es de confianza» solo en el navegador: cualquiera lo falsifica.
2. Confiar por defecto o tildar «confiar» de antemano.
3. Medir la inactividad solo con la duración de la cookie: un aparato que no mueve nada sigue entrando.
4. Escribir en la base la actividad en cada pedido.
5. No revocar los aparatos al cambiar la contraseña o el 2FA.
6. Sesiones eternas en aparatos desconocidos.
7. Perder lo que la persona estaba escribiendo al vencer la sesión, sin avisar.

## Proyectos que ya tienen su propia sesión
Los proyectos con login existentes (cursos, ELCLON, NuevaAcademia, PSCHECK, KBenLinea, etc.) tienen su esquema. Esta regla se aplica al **tocar el login o la sesión** o cuando Alberto lo pida; no se cambia a ciegas, porque tocar sesiones puede dejar a todos afuera. Antes de migrar uno, hay que planificarlo (`repa-funcion`) y avisar.
