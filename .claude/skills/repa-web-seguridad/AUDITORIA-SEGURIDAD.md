# Auditoría de seguridad — guía para repetirla y para crear sistemas sin agujeros

Esta guía sale de la auditoría completa de Repa Center (V1.14.0). Sirve para dos cosas:

- **Parte A — Auditar un sistema que ya existe** (parecido a este: Next.js con App Router y Server Actions, Postgres, almacenamiento de archivos tipo R2/S3, Vercel; uno o varios clientes/talleres dentro de la misma base).
- **Parte B — Crear un sistema nuevo** que nazca con estas reglas ya cumplidas.

Cómo usarla con Claude Code:

- Sistema existente: copiar este archivo a `docs/AUDITORIA-SEGURIDAD.md` del otro repo y pedir: *«Hacé la auditoría de seguridad siguiendo docs/AUDITORIA-SEGURIDAD.md, parte A. Corregí todo lo que encuentres, probalo y no dejes pendientes.»*
- Sistema nuevo: copiarlo al repo vacío y agregar en su `CLAUDE.md` la línea *«Seguridad: cumplir siempre docs/AUDITORIA-SEGURIDAD.md, parte B. Toda función nueva pasa el checklist de la sección B.12 antes de mostrarse.»*

Los nombres de funciones (`requireUser`, `assertOwn`, `sid`, `tooMany`…) son los de Repa Center. En otro sistema pueden llamarse distinto: lo que importa es que **exista una función que haga eso y que se use en todos lados**.

---

# PARTE A — Cómo auditar un sistema existente

## A.1 Reglas del trabajo

1. **Primero leer, después tocar.** Se hace el inventario completo antes de corregir nada, para no arreglar lo mismo dos veces de formas distintas.
2. **Cada hallazgo se confirma en el código** (archivo y línea) y, si se puede, se reproduce en local. Un hallazgo que no se puede explicar con un caso concreto («quién, hace qué, y qué consigue») no es un hallazgo.
3. **Cada arreglo lleva su prueba**: prueba de lógica pura para las reglas, prueba con base real para el SQL, y una pasada en el navegador para el flujo.
4. **Los datos reales se miran solo en modo lectura** (contar filas raras: montos negativos, tokens en texto plano, duplicados). Nunca se corrigen datos de producción sin avisar.
5. **Nunca se escribe una contraseña, token o clave** en el repo, en el informe ni en la conversación.
6. **Lo que no se cambia se anota con el motivo.** No queda nada «para después» sin decisión.

## A.2 Método: cuatro revisiones en paralelo

Se lanzan cuatro revisiones de solo lectura, cada una con una pregunta distinta. Así no se mezclan y cada una lee todo lo suyo. Cada revisión devuelve una lista con: archivo:línea, qué pasa, quién lo puede aprovechar, gravedad y arreglo propuesto.

| # | Revisión | Qué lee | Pregunta central |
|---|----------|---------|------------------|
| 1 | Rutas API y páginas | `src/app/api/**`, páginas con `[id]` o `[token]` | ¿Cada ruta comprueba sesión, rol y que el id sea del taller? ¿Las públicas tienen límite? |
| 2 | Acciones del servidor | `src/app/**/actions*.ts` | ¿Cada acción valida permiso y entrada **en el servidor**? ¿Alguna confía en un campo oculto del formulario? |
| 3 | Sesión, tokens y cabeceras | `auth`, login, llaves, Google, cookies, `next.config`, proxy/middleware | ¿Qué pasa si me roban la cookie cinco minutos? ¿Los tokens sirven para otra cosa que para lo que se crearon? |
| 4 | SQL y aislamiento | `src/lib/**` con consultas, `db/schema.sql` | ¿Hay alguna consulta sin `shop_id`? ¿Algún valor concatenado? ¿Algo que dos pedidos a la vez puedan romper? |

Además, a mano:

```bash
npm audit --omit=dev                     # dependencias con fallas conocidas
git log -p --all -S 'sk_live' | head     # (y variantes: 'password=', 'BEGIN PRIVATE', 'postgres://') secretos en el historial
git ls-files | grep -Ei '\.(env|pem|key|png|jpg)$'   # archivos que no deberían estar (claves, capturas con datos)
curl -sI https://<dominio>/ | grep -Ei 'content-security|strict-transport|x-frame|referrer|permissions|cross-origin'
```

## A.3 Checklist por área

Cada punto dice qué buscar y cómo se arregla. Los marcados con ★ fueron agujeros reales encontrados en esta auditoría.

### 1. Cuentas, roles y escalada de permisos

- [ ] Toda ruta y acción comprueba sesión y rol **en el servidor**. Ocultar el botón no cuenta.
- [ ] ★ **Un administrador no puede tocar a uno de más rango.** Otro admin del mismo taller podía restablecer la contraseña del dueño de la plataforma, bajarle el rol o generarle un link de activación, y así entrar como él. Arreglo: la cuenta `is_owner` solo la modifica ella misma; cualquier intento devuelve «sin permiso».
- [ ] ★ **Las páginas de edición piden el mismo permiso que la acción.** Había pantallas (editar orden, firma, compras) que un técnico sin permiso podía abrir escribiendo la dirección. Arreglo: `requirePerm('…')` en la página **y** en la acción.
- [ ] Nadie puede darse permisos a sí mismo ni desactivarse si es el último admin.
- [ ] ★ **Dar de baja o restablecer una cuenta corta todos sus accesos**: sesiones, dispositivos de confianza, llaves de acceso, suscripciones push. Arreglo: una sola función `revokeAccess(userId)` que se llama en esos casos.
- [ ] Los módulos apagados se chequean en el servidor (un módulo apagado no acepta acciones aunque se llame a mano).

### 2. Sesión y cookies

- [ ] Cookie de sesión firmada (HMAC), `httpOnly`, `secure`, `sameSite=lax` o `strict`, con vencimiento **dentro del valor firmado** (no confiar en el `maxAge` de la cookie).
- [ ] ★ **Lo que deja un acceso duradero pide haber ingresado hace poco.** Con una cookie robada por minutos se podía marcar el dispositivo como «de confianza» (30 días), registrar una llave de acceso o vincular una cuenta de Google: el ladrón se quedaba adentro para siempre. Arreglo: la sesión guarda la hora de ingreso (`loginAt`) y esas tres operaciones exigen `freshLogin(user, 15 min)`; si no, se cierra la sesión y se pide ingresar de nuevo.
- [ ] ★ **Salir cierra de verdad**: borrar la cookie y también el dispositivo de confianza en la base, para que una copia de la cookie deje de servir.
- [ ] Cambiar o restablecer la contraseña invalida las sesiones largas.
- [ ] ★ **Renovar la sesión no reinicia el reloj.** Cambiar una preferencia volvía a firmar la sesión con vencimiento nuevo. Arreglo: al re-firmar se conserva la hora de ingreso original.
- [ ] Un solo lugar decide si la cookie es `secure` (`cookieSecure()`); no repetir `process.env.NODE_ENV === 'production'` por todo el código.

### 3. Ingreso (login) y contraseñas

- [ ] Mensaje único («correo o contraseña incorrectos»), y comparar contra un hash falso cuando el correo no existe, para que tarde lo mismo.
- [ ] ★ **Límite de intentos en tres niveles**: por IP, por correo + IP, y **por correo solo** (un atacante con muchas IP probaba contraseñas sin tope sobre una misma cuenta). Valores usados: 15 / 8 / 40 en la ventana.
- [ ] ★ **Tope de intentos también para «contraseña actual»** al cambiar la clave con sesión abierta (6 cada 15 minutos): si no, una sesión robada sirve para adivinarla.
- [ ] Contraseñas con `scrypt`/`argon2`/`bcrypt`, largo mínimo, nunca en logs.
- [ ] Tokens de activación/restablecimiento: en la base **solo el hash**, un solo uso, con vencimiento. ★ Se sacó la búsqueda por token en texto plano que quedaba «por compatibilidad».
- [ ] Activar una cuenta corta los accesos anteriores y queda en el registro de auditoría.
- [ ] La tabla de intentos se limpia sola (cron).

### 4. Llaves de acceso (WebAuthn) y Google

- [ ] ★ **El desafío es de un solo uso.** Se podía reutilizar la misma respuesta dentro de su vigencia. Arreglo: tabla `webauthn_used(hash)`; al verificar se inserta y, si ya estaba, se rechaza.
- [ ] El `state` de OAuth es un token firmado, con propósito y vencimiento corto, atado al navegador por cookie.
- [ ] Vincular Google o registrar una llave exige ingreso reciente (punto 2) y avisa al usuario (notificación + auditoría).
- [ ] El ingreso por llave o Google también queda en el registro de intentos y de auditoría.

### 5. Tokens firmados y links públicos

- [ ] ★ **Cada token sirve para una sola cosa.** Todos los tokens firmados usaban la misma clave: uno emitido para «consultar mi reparación» se aceptaba donde se esperaba otro tipo. Arreglo: `sign(payload, ttl, 'proposito')` deriva una clave distinta por propósito (`HMAC(secreto, proposito)`), y `verify` exige el mismo.
- [ ] Comparaciones de firmas y secretos con `timingSafeEqual`.
- [ ] ★ **Los links públicos vencen.** Un link de firma servía para siempre. Arreglo: constantes `PUBLIC_LINK` (60 días sin firmar; 7 días después de firmado).
- [ ] ★ **Una página pública no muestra datos personales cuando ya cumplió su fin.** El link de firma, una vez firmado, seguía mostrando nombre, teléfono, equipo y problema; el de compra, vendedor e IMEI. Arreglo: después de firmar (o si se anuló) muestra solo «ya está firmado».
- [ ] ★ **Un link secreto recién generado no viaja en la dirección.** Los links de activación, presupuesto e invitación se pasaban como `?link=<token>`: quedaban en el historial del navegador y en los logs del servidor. Arreglo: cookie `httpOnly` de 10 minutos (`setFlash`/`readFlash`) y en la dirección solo una marca `=1`.
- [ ] ★ Páginas con token: `Referrer-Policy: no-referrer` y `X-Robots-Tag: noindex` (lista `tokenPages` en `next.config.mjs`), para que el token no se filtre a otro sitio ni a buscadores.
- [ ] El taller (o cliente) de un flujo público sale **del registro**, nunca de un parámetro que manda el navegador.
- [ ] Las operaciones de un solo uso se resuelven en una sola sentencia (`update … where signed_at is null returning`), no con «leo y después escribo».

### 6. Aislamiento entre talleres/clientes (lo más crítico)

- [ ] Toda tabla de negocio tiene `shop_id not null` y **toda** consulta filtra por él.
- [ ] Todo id que llega del navegador pasa por `assertOwn(tipo, id)`; si no es del taller: 404, como si no existiera.
- [ ] ★ **Los hijos se validan contra el padre real.** Para borrar una foto o un repuesto de una orden, la acción recibía el id de la orden desde el formulario: se podía mandar una orden propia y una foto ajena. Arreglo: la orden se saca del registro de la foto, no del formulario.
- [ ] ★ Asociaciones cruzadas: una foto solo se asocia a un equipo de la misma compra; la foto «principal» pública tiene que ser del mismo equipo y estar marcada pública.
- [ ] ★ Funciones auxiliares que reciben un token (borradores, patrones) también filtran por taller.
- [ ] Índices únicos `(shop_id, …)`, no globales.
- [ ] Prueba fija: con dos talleres cargados, cada lista y cada detalle del taller A no devuelve nada del B.

### 7. Entradas y validación

- [ ] ★ **Tope de largo en todo texto** (`clip(valor, máximo)`): había campos sin límite (notas, plantillas, datos del taller, clientes) con los que se podía llenar la base.
- [ ] ★ **Números con rango** (`numIn(valor, mínimo, máximo)`): se aceptaban costos negativos, cantidades enormes y `NaN`. Además, restricciones `check` en la base (creadas `not valid` para no frenar la migración con datos viejos).
- [ ] ★ **Páginas y ids no numéricos**: `?page=Infinity`, `?page=1e30` o `/orden/abc` daban error 500. Arreglo: `pageNum()` para la paginación y, en `query()`, si un parámetro numérico no es finito → 404.
- [ ] ★ Fechas validadas (`validDay`), correos validados, listas con tope de elementos (ej. 20 equipos por ingreso).
- [ ] ★ `returnTo`/redirecciones: solo rutas internas contra una expresión estricta; nunca una dirección completa que llega del navegador.
- [ ] JSON de entrada: se filtran `null` y tipos inesperados antes de usarlos (un `null` rompía el alta pública con 500).
- [ ] Nunca se muestra `error.message` al usuario (★ se filtraba el mensaje del proveedor de archivos).

### 8. Archivos e imágenes

- [ ] Toda imagen pasa por `sharp` (re-codificada) con tope de tamaño y de dimensiones. ★ **Las firmas también**: llegaban como imagen en base64 y se guardaban tal cual. Arreglo: `cleanSignature()`.
- [ ] Nunca se confía en el nombre ni en el tipo que declara el navegador.
- [ ] Las fotos privadas se sirven solo con sesión, permiso y pertenencia; ★ los archivos de un módulo piden el permiso de ese módulo (403 si no).
- [ ] Caché: lo privado `private` y corto; solo lo público e inmutable lleva caché largo. ★ Una foto propia se servía con caché público.
- [ ] Documentos de identidad y comprobantes: nunca en pantallas públicas ni impresas.

### 9. SQL

- [ ] Siempre parámetros (`$1`); identificadores dinámicos solo desde listas blancas.
- [ ] ★ **Búsquedas con `like`**: escapar `%`, `_` y `\` (`escapeLike`).
- [ ] Toda lista con `limit` (★ varias no lo tenían).
- [ ] ★ **Carreras**: lo que no puede pasar dos veces (regenerar una ficha, aceptar un traspaso, firmar) se protege con una sola sentencia, índice único parcial, `for update` o un candado (`oneAtATime()` con `pg_advisory_xact_lock`). El doble clic creaba dos registros.
- [ ] ★ El stock nunca queda negativo (`greatest(…, 0)` + `check`).
- [ ] Guardados de varias filas en una sola sentencia o transacción (★ las preferencias se guardaban en dos pasos y podían quedar a medias).
- [ ] Cada consulta nueva tiene prueba de humo con base real (ver A.5).

### 10. Rutas públicas y abuso

- [ ] ★ **La IP sale de un solo lugar** (`clientIpFrom()`): se leía `x-forwarded-for` a mano, que el visitante puede inventar para saltear los límites. En Vercel se usa primero `x-vercel-forwarded-for`.
- [ ] Rutas que tocan datos (consulta, login, turnos): límite en la base (`tooMany()`).
- [ ] ★ Rutas baratas (visitas, vista previa, QR): límite en memoria (`memLimited()`), para que no se puedan usar para gastar cómputo.
- [ ] ★ **Búsqueda pública por documento**: además del tope por IP, tope por documento (se guarda una huella HMAC, no el documento), para que no se pueda recorrer desde muchas IP.
- [ ] ★ Endpoints que generan imágenes aceptan solo los parámetros esperados (uno extra → 404) y devuelven caché: si no, cada dirección distinta es una imagen nueva que se paga.
- [ ] Datos enmascarados en lo público (★ el nombre mostraba demasiadas letras: ahora 2 + •••).
- [ ] Cancelar o modificar algo público pide un dato que solo conoce el cliente (★ cancelar un turno ahora pide los últimos 4 dígitos del teléfono además del documento).
- [ ] Crons protegidos con secreto comparado con `timingSafeEqual`; baratos e idempotentes.

### 11. Push, webhooks y pedidos hacia afuera

- [ ] ★ **El servidor solo llama a hosts de una lista blanca.** La dirección de la suscripción push la manda el navegador: se podía hacer que el servidor llamara a cualquier dirección (interna incluida). Arreglo: `isPushEndpoint()` (solo Google, Mozilla, Apple, Microsoft), al guardar y al enviar.
- [ ] ★ Una suscripción no se puede «robar»: el `on conflict` solo actualiza si es del mismo usuario o trae la misma clave.
- [ ] No se mandan avisos a usuarios desactivados.
- [ ] Direcciones que carga el usuario (mapas, redes): solo `https` y dominios esperados.

### 12. Exportaciones (CSV/Excel)

- [ ] ★ **Inyección de fórmulas**: una celda que empieza con `=`, `+`, `-` o `@` se ejecuta al abrir el archivo en Excel. Un cliente podía poner una fórmula como nombre. Arreglo: `csvCell()` (apóstrofo adelante y comillas) y `csvHeaders()` (`no-store`, descarga).

### 13. Cabeceras y navegador

- [ ] CSP, HSTS, `X-Content-Type-Options`, `X-Frame-Options`/`frame-ancestors`, `Referrer-Policy`, `Permissions-Policy`.
- [ ] ★ `Cross-Origin-Opener-Policy: same-origin` global y `Cross-Origin-Resource-Policy: same-origin` en panel y API (menos lo que tiene que verse desde afuera: logo, perfil, fotos del catálogo).
- [ ] Ningún script, fuente o recurso externo sin ajustar la CSP.
- [ ] `robots.txt` y `noindex` en todo lo privado o con token.

### 14. Bloqueador de bots / middleware

- [ ] ★ **El bloqueador no puede dejar afuera a un usuario real**: una imagen puesta en otro sitio apuntando al señuelo bloqueaba la IP del visitante (y de toda su oficina). Arreglo: el señuelo solo cuenta en navegación directa; un bloqueado puede llegar igual a la página de ingreso.
- [ ] ★ **No se saltea con una cookie inventada**: alcanzaba con mandar una cookie con el nombre de la sesión. Arreglo: se verifica la firma.
- [ ] ★ Las IP se comparan exactas (un prefijo de texto dejaba pasar `1.2.3.40` por estar permitido `1.2.3.4`).
- [ ] ★ La memoria del bloqueador tiene tope y las marcas se vencen.
- [ ] Los bots «buenos» solo reciben 429, nunca 403.

### 15. Registro de auditoría y avisos

- [ ] Toda acción sensible llama a `audit()`: usuarios, contraseñas, llaves, dispositivos, links, textos legales, anulaciones, ventas. ★ Faltaba en varias (crear taller, clientes, compras, turnos).
- [ ] Eventos de seguridad avisan al dueño de la cuenta (llave nueva, Google vinculado).
- [ ] El registro no guarda contraseñas ni tokens.

### 16. Repositorio y dependencias

- [ ] `npm audit --omit=dev` en cero.
- [ ] Sin secretos en el repo ni en el historial; `.env*` ignorado.
- [ ] ★ Sin archivos sueltos: había capturas de pantalla con datos de prueba subidas por error.
- [ ] Los motores de prueba (base en memoria) no entran en el paquete de producción.

## A.4 Qué se decidió no cambiar (y por qué)

Para decidirlo de nuevo en cada sistema; ninguno es explotable por sí solo.

| Tema | Motivo |
|------|--------|
| Tokens de links públicos en texto plano en la base (firma, pre-ingreso, compra, catálogo) | El link y el QR se vuelven a mostrar en el panel. Se compensó con vencimiento y con menos datos en la página. En un sistema nuevo: guardar el hash si el link se muestra una sola vez. |
| Largo mínimo del secreto de sesión (16) | No se subió a 32 para no arriesgar producción sin ver el largo actual. En un sistema nuevo: exigir 32 desde el día uno. |
| Firma del `id_token` de Google sin verificar | Llega directo desde Google por TLS en el intercambio del código (no pasa por el navegador). |
| Estado del bloqueador de bots en memoria | Por instancia; alcanza para su fin y no cuesta base de datos. |
| Sesiones cortas que no se invalidan al salir | Duran como máximo 12 horas y no hay tabla de sesiones; las largas sí se invalidan. En un sistema nuevo: ver B.2. |
| Un admin puede ver si un correo ya existe al crear un usuario | Inherente al ingreso por correo; solo lo ve un admin con sesión. |

## A.5 Cómo se verifica

1. `npx tsc --noEmit` sin errores.
2. **Pruebas de reglas** (`tests/seguridad.test.ts`): CSV, límites en memoria, IP del cliente, hosts de push, tokens con propósito (uno de un tipo no pasa como otro), `clip`/`numIn`/`pageNum`/`validDay`, bloqueador.
3. **Pruebas con base real** (`tests/humo-consultas.test.ts`, Postgres en memoria con dos talleres): cada consulta tocada se ejecuta; un taller no ve al otro; las restricciones rechazan negativos; el índice único frena el duplicado; el desafío no se usa dos veces; el link vencido no devuelve nada.
4. **Migración dos veces seguidas** sobre una copia: tiene que ser idempotente.
5. **Build y servidor real** (`npm run build && npm start`), log sin errores.
6. **`curl`** sin sesión: cabeceras, rutas del panel redirigen, parámetros raros dan 404/400 (nunca 500), ráfagas dan 429.
7. **Navegador (Playwright)** con tres usuarios: dueño, otro admin y un técnico sin permisos. Para cada agujero corregido, repetir el ataque y ver que falla: el admin no puede tocar al dueño; el técnico es redirigido o recibe 403; ids de otro taller → 404; firmar, y volver a abrir el link, no muestra datos; salir y reusar la cookie copiada no entra.
8. **Datos reales en modo lectura**: contar lo que las reglas nuevas prohíben (negativos, duplicados, tokens en texto plano) antes de migrar.
9. **Después del deploy**: versión nueva en línea, portada e ingreso en 200, panel redirige, cabeceras nuevas presentes, sin errores en los logs.

Anotar siempre **qué no se pudo probar en vivo** (en esta auditoría: el vencimiento real de los 15 minutos, el vínculo con Google, el push real y el alta completa de una llave).

## A.6 Informe final

En lenguaje claro, sin jerga: qué se encontró (de más grave a menos), qué se corrigió, qué cambia para los usuarios, qué se probó y qué no, qué se decidió no cambiar y por qué, y qué hay que migrar en la base.

---

# PARTE B — Reglas para un sistema nuevo (que nazca sin agujeros)

Armar estas piezas **antes** de la primera pantalla. Cada una es un archivo chico en `src/lib/`; después solo se usan.

## B.1 Piezas base (crear el primer día)

| Archivo | Qué da | Regla de uso |
|---------|--------|--------------|
| `db.ts` | Un solo pool chico; `query()` con parámetros; número no finito → 404 | Nadie abre conexiones fuera de acá |
| `auth.ts` | `sign/verify` con propósito y vencimiento, `requireUser`, `requireAdmin`, `requirePerm`, `freshLogin`, `cookieSecure`, hash de contraseñas, `hashToken` | Toda ruta o acción empieza con uno de los `require…` |
| `tenant.ts` | `sid()` (cliente de la sesión), `assertOwn(tipo, id)`, `owns()` | Todo id del navegador pasa por `assertOwn` |
| `form.ts` | `str`, `int`, `clip`, `numIn`, `validDay`, `pageNum` | Ninguna acción lee `formData` a mano |
| `constants.ts` | Topes (`MAX_AMOUNT`, largos, límites públicos, vencimientos de links, minutos de sesión) | Nada de números sueltos |
| `client-ip.ts` | `clientIpFrom(headers)` | Nadie lee cabeceras de IP a mano |
| `rate.ts` / `mem-limit.ts` | `tooMany()` (en la base) y `memLimited()` (en memoria) | Toda ruta pública lleva uno de los dos |
| `audit.ts` | `audit(acción, detalle)` | Toda acción sensible lo llama |
| `storage.ts` | `storeImage()` (pasa por `sharp`, tope de tamaño, clave por cliente) | Ninguna imagen se guarda sin pasar por acá; nada de imágenes en la base |
| `csv.ts` | `csvCell`, `csvHeaders` | Todo CSV sale de acá |
| `flash.ts` | `setFlash/readFlash` | Los links secretos recién creados nunca van en la dirección |
| `once.ts` | `oneAtATime(espacio, id, fn)` | Operaciones que no se pueden repetir en paralelo |
| `push-hosts.ts` (si hay push/webhooks) | Lista blanca de hosts | El servidor no llama a direcciones que elige el usuario |

## B.2 Sesión y cuentas

- Cookie firmada, `httpOnly`, `secure`, `sameSite=lax`; vencimiento y hora de ingreso **dentro** del valor firmado. Secreto de 32 caracteres o más, solo en variable de entorno; la app no arranca si falta o es corto.
- Mejor que en Repa Center: **tabla de sesiones** (solo el hash del identificador) para poder cerrar cualquier sesión al salir, al cambiar la clave o al dar de baja.
- Ingreso: mensaje único, hash falso para igualar tiempos, límites por IP / correo + IP / correo, limpieza periódica de la tabla de intentos.
- Tokens de activación, restablecimiento e invitación: aleatorios (32 bytes), en la base solo el hash, un uso, con vencimiento.
- Jerarquía escrita y probada: dueño de la plataforma > admin del cliente > resto. Nadie modifica a alguien de más rango ni se sube permisos. No se puede quedar un cliente sin admin.
- Baja o restablecimiento → `revokeAccess()` (sesiones, dispositivos, llaves, push).
- Todo lo que crea un acceso duradero (recordar dispositivo, llave, Google, cambiar correo o clave) pide ingreso reciente o la contraseña actual, con tope de intentos.

## B.3 Varios clientes en la misma base

- `shop_id not null` en toda tabla de negocio, índice `(shop_id, …)`, únicos por cliente.
- Las funciones de datos reciben el `shopId` como primer argumento o lo sacan de `sid()`; **no existe** una función que lea por id sin cliente.
- Los hijos se validan por el padre real (join), nunca por un id de padre que manda el formulario.
- Flujos públicos: el cliente sale del registro del token.
- Desde el primer día, la prueba con dos clientes (B.11).

## B.4 Entradas

- Todo texto con `clip()`; todo número con `numIn()`; toda fecha con `validDay()`; toda página con `pageNum()`; toda lista con tope de elementos.
- En la base, `check` para lo que no puede pasar nunca (montos y stock no negativos, estados de una lista).
- Redirecciones solo a rutas internas validadas.
- Texto con formato: marcas propias (negrita, listas) dibujadas por un componente; nunca HTML del usuario, nunca `dangerouslySetInnerHTML` con datos.
- Errores: mensaje claro al usuario, detalle solo en logs.

## B.5 SQL

- Siempre parámetros; identificadores dinámicos desde lista blanca; columnas calificadas con `join`; `limit` en toda lista; `like` con `escapeLike`.
- Lo que cambia varias filas va en una sentencia o en una transacción.
- Lo de un solo uso: `update … where <todavía no pasó> returning` o índice único parcial.
- Cambios de esquema idempotentes (`if not exists`), en un solo archivo, y la migración se corre dos veces.

## B.6 Links y páginas públicas

- Tokens aleatorios largos; con vencimiento (constante); con propósito.
- La página muestra lo mínimo y, cuando el link ya cumplió su fin, solo un mensaje.
- `noindex`, `Referrer-Policy: no-referrer`, límite de pedidos, y sin datos personales en la vista previa al compartir.
- El link recién creado se muestra con `flash`, no en la dirección.
- Nunca decir si un dato existe o no («si los datos son correctos, vas a ver…»).

## B.7 Archivos

- Todo por `storeImage()`; claves por cliente (`fotos/cliente-N/…`); privadas por defecto, servidas con sesión, permiso y pertenencia.
- Lo público se marca explícitamente y se revisa en cada pedido (publicado + del tipo correcto + marcado público).
- Respaldo que cubra todas las carpetas.

## B.8 Rutas públicas, crons y pedidos hacia afuera

- Cada ruta pública: límite, parámetros esperados solamente, respuesta cacheable si se puede.
- Crons con secreto (`timingSafeEqual`), idempotentes, con limpieza de tablas que crecen solas.
- El servidor solo llama a hosts de lista blanca.

## B.9 Cabeceras (en `next.config`)

`Content-Security-Policy` (sin recursos externos), `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `frame-ancestors 'none'`, `Referrer-Policy: strict-origin-when-cross-origin` (y `no-referrer` en páginas con token), `Permissions-Policy` cerrada, `Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Resource-Policy: same-origin` en panel y API. `X-Robots-Tag: noindex` en panel, API y páginas con token.

## B.10 Registro y avisos

- `audit()` en: altas, bajas y cambios de usuarios y permisos; contraseñas; llaves y dispositivos; links generados; textos legales; anulaciones; exportaciones; cambios de configuración.
- Aviso al usuario cuando se agrega un método de ingreso a su cuenta.
- Pantalla para que el admin vea el registro.

## B.11 Pruebas que tienen que existir desde el principio

- Reglas puras (sin base) para todo lo de `form.ts`, tokens con propósito, límites, CSV.
- Base real en memoria (PGlite) con **dos clientes**: cada consulta se ejecuta y se comprueba que no cruza datos.
- CI: tipos, pruebas, migración dos veces, build.
- Guion de navegador con tres usuarios (dueño, admin, usuario sin permisos) que recorre todas las rutas y prueba ids ajenos.

## B.12 Checklist para cada función nueva

Antes de mostrarla:

1. ¿La página y la acción piden sesión, rol y permiso en el servidor?
2. ¿Cada id que llega del navegador pasa por `assertOwn`? ¿Los hijos se validan por su padre real?
3. ¿Cada consulta filtra por cliente, usa parámetros, tiene `limit` y prueba de humo?
4. ¿Cada campo tiene tope de largo o de rango?
5. ¿Puede pasar dos veces si hago doble clic? Si no debe: sentencia única, índice único o `oneAtATime`.
6. ¿Es pública? Límite, token con vencimiento, datos mínimos, `noindex`, sin revelar si algo existe.
7. ¿Guarda archivos? `storeImage`, privados, clave por cliente.
8. ¿Genera un link secreto? `flash`, hash en la base si se puede.
9. ¿Deja un acceso duradero o cambia permisos? Ingreso reciente + `audit()` + aviso.
10. ¿Exporta datos? `csvCell`, `no-store`, permiso.
11. ¿Llama a un servidor externo con una dirección que eligió el usuario? Lista blanca.
12. ¿El mensaje de error le sirve al usuario y no cuenta nada interno?
13. Probado con otro cliente y con un usuario sin permisos: 404 / 403 / redirección, nunca 500.

## B.13 Lo que nunca

- Contraseñas, tokens o claves en el repo, en logs o en respuestas.
- Imágenes o archivos en la base de datos.
- HTML del usuario mostrado tal cual.
- Un `like '%…%'` con texto sin escapar, o un valor concatenado en SQL.
- Un token que sirva para dos cosas.
- Un link secreto en la dirección de una redirección.
- Confiar en un campo oculto del formulario para saber de quién es algo.
- Leer la IP de `x-forwarded-for` a mano.
- «Deshacer» algo sellado o firmado: se anula y se crea uno nuevo.
