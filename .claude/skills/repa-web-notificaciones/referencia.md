# Referencia técnica de notificaciones

Complemento de `SKILL.md` (que manda en las reglas de horario y de envío). Esto es la receta con código, sacada de Repa Center (Next.js App Router, Postgres con `pg`, Vercel). **Dónde dice «dueño de la plataforma / `is_owner`», en cada proyecto es el admin del proyecto. Dónde dice «taller/shop», es la cuenta o el tenant del proyecto (si el proyecto no es multi-cuenta, se omite `shop_id`).** La sección 11 de abajo se reemplaza por la §A de este archivo: el panel de envío con horarios.

---

## A. Panel de envío con horarios (reemplaza a la sección 11)

### Tabla de programadas
```sql
create table if not exists notificaciones_programadas (
  id            serial primary key,
  destino       text not null check (destino in ('todos','grupo')),  -- "a una persona" NO se programa: sale al instante
  grupo         text,                          -- ej. 'alumnos' | 'equipo' (solo si destino = 'grupo')
  title         text not null,
  body          text,
  url           text,
  enviar_desde  timestamptz not null,          -- las 09:00 AR del día siguiente
  enviada_at    timestamptz,
  cancelada_at  timestamptz,
  creada_por    int references users (id) on delete set null,
  creada_at     timestamptz not null default now()
);
create index if not exists notif_prog_pend_idx on notificaciones_programadas (enviar_desde)
  where enviada_at is null and cancelada_at is null;
```

### «Mañana 09:00 de Argentina» (sin depender de la hora del servidor)
```ts
/** Instante UTC que equivale a las 09:00 del día SIGUIENTE en Argentina (UTC-3 fijo, sin horario de verano). */
export function proximas9AR(ahora = new Date()): Date {
  const arg = new Date(ahora.getTime() - 3 * 3600_000);              // "reloj" de Argentina
  const y = arg.getUTCFullYear(), m = arg.getUTCMonth(), d = arg.getUTCDate() + 1;
  return new Date(Date.UTC(y, m, d, 12, 0, 0));                      // 09:00 AR = 12:00 UTC
}
// Tests: 22:30 AR (01:30 UTC del día siguiente) -> día siguiente ARGENTINO; 00:10 AR; 08:59 AR.
```

### Acción del panel (servidor)
```ts
// solo admin (rol real de la sesión). Valida: título<=80, mensaje<=280, link con safeInternalLink, confirmación marcada.
export async function enviarAviso(form: FormData) {
  const user = await requireAdmin();                    // 403 si no es admin
  const { destino, personaId, grupo, title, body, url, confirmo } = parse(form);
  if (!confirmo) throw new Error('Falta confirmar');
  if (destino === 'persona') {
    // AL INSTANTE: campanita + push solo a esa persona
    await notify({ shopId: user.shopId, userId: personaId, kind: 'aviso', title, body, url });
    await audit('aviso.persona', { por: user.id, a: personaId });
  } else {
    // A TODOS / GRUPO: se programa, NUNCA sale ahora
    await query(`insert into notificaciones_programadas (destino, grupo, title, body, url, enviar_desde, creada_por)
                 values ($1,$2,$3,$4,$5,$6,$7)`, [destino, grupo ?? null, title, body, url, proximas9AR(), user.id]);
    await audit('aviso.programado', { por: user.id, destino, grupo });
  }
}
// Cancelar: update notificaciones_programadas set cancelada_at = now() where id = $1 and enviada_at is null
```

### En el cron de las 09:05 AR
```ts
// reservar primero, mandar después (idempotente)
const toca = await query(`update notificaciones_programadas set enviada_at = now()
  where enviada_at is null and cancelada_at is null and enviar_desde <= now() returning *`);
for (const p of toca) await broadcast('aviso', { title: p.title, body: p.body, url: p.url }, { grupo: p.grupo });
await query(`delete from notificaciones_programadas where enviada_at < now() - interval '90 days'`);
```

Pantalla: buscador de persona (nombre o email), selector de destino con el texto «Sale ahora» / «Sale mañana a las 09:00», casilla de confirmación, lista de programadas con «Cancelar» e historial. Nunca un botón de «a todos ahora».

---

# Sistema de notificaciones (campanita + push + cartel de bienvenida)

Guía para **replicar en otro sistema** lo que hoy funciona en Repa Center. Está armada con lo que realmente corre en producción (Next.js App Router, Postgres con `pg` sin ORM, Vercel). Si el otro sistema usa otro stack, los conceptos y el orden de armado valen igual.

> Regla de oro: **nunca guardar claves en el repo.** Las claves VAPID y `CRON_SECRET` van solo en variables de entorno.

---

## 1. Qué se arma (visión general)

| Pieza | Para qué sirve | Funciona con la app cerrada |
|---|---|---|
| **Campanita** (barra superior en celular, barra lateral en PC) | Contador de no leídas, lista de las últimas y sonido | No: solo con el panel abierto |
| **Push web** (Web Push + service worker) | Notificación del sistema operativo en celular/compu | **Sí** |
| **Pantalla `/panel/notificaciones`** | Historial completo + «Configurar avisos» (qué tipos recibe cada usuario) | — |
| **Avisos automáticos** (cron diario) | Resúmenes agrupados: demoradas, sin retirar, etc. | Sí (llegan por push) |
| **Cartel de bienvenida** | Primer ingreso: llave de acceso, instalar la app, activar notificaciones | — |
| **Aviso a todos / a talleres elegidos** | El dueño de la plataforma manda mensajes | Sí |
| **Aviso de novedades** | Una sola notificación diaria con lo nuevo del sistema | Sí |

Flujo de una notificación:

```
evento del negocio ──► notify() ──┬─► INSERT en notifications  ──► campanita (polling 45 s) + pantalla
                                  └─► pushToShop() ──► web-push ──► servicio push del navegador ──► service worker ──► notificación del sistema
```

`notify()` **nunca corta lo que la dispara**: si falla, solo escribe en el log.

---

## 2. Base de datos

Todo idempotente (`if not exists`) y en el mismo archivo de esquema.

```sql
-- Notificaciones. user_id null = para todo el taller/cuenta; con valor = solo para ese usuario.
create table if not exists notifications (
  id         serial primary key,
  shop_id    int not null references shop (id),     -- tu "tenant" (taller, empresa, cuenta)
  user_id    int references users (id) on delete cascade,
  kind       text not null,                          -- tipo (ver sección 4)
  title      text not null,
  body       text,
  url        text,                                   -- ruta interna a la que lleva al tocarla
  created_at timestamptz not null default now()
);
create index if not exists notifications_shop_idx on notifications (shop_id, created_at desc);

-- "Todo lo anterior a esta fecha ya está leído" (un solo timestamp por usuario, sin fila por lectura).
alter table users add column if not exists notif_seen_at timestamptz not null default now();
-- Tipos que ese usuario desactivó (vacío = recibe todo). Se filtra AL LEER: reactivar muestra lo viejo.
alter table users add column if not exists notif_off text[] not null default '{}';

-- Un dispositivo (navegador o celular) por fila.
create table if not exists push_subscriptions (
  id         serial primary key,
  shop_id    int not null references shop (id),
  user_id    int not null references users (id) on delete cascade,
  endpoint   text not null unique,
  p256dh     text not null,
  auth       text not null,
  created_at timestamptz not null default now()
);
create index if not exists push_subscriptions_user_idx on push_subscriptions (shop_id, user_id);

-- Cartel de bienvenida: se guarda cuándo lo aceptó.
alter table users add column if not exists welcome_seen_at timestamptz;

-- Avisos únicos ya enviados (novedades por versión y el aviso de bienvenida).
create table if not exists release_announced (
  id           text primary key,
  announced_at timestamptz not null default now()
);
```

Por qué así:
- **`notif_seen_at` en vez de «leída» por fila**: «Marcar leídas» es un solo `update`, y una notificación nueva siempre aparece como no leída (`created_at > notif_seen_at`).
- **`notif_off` filtrado al leer**: el usuario puede apagar un tipo y volver a prenderlo sin perder historial.
- **`endpoint unique`**: re-suscribirse el mismo navegador no duplica filas (`on conflict (endpoint) do update`).

---

## 3. Variables de entorno y dependencias

```bash
npm i web-push
npm i -D @types/web-push
```

Generar las claves **una sola vez** (no se commitean ni se pegan en chats):

```bash
npx web-push generate-vapid-keys
```

Cargarlas en el hosting (Vercel → Settings → Environment Variables), en Production:

| Variable | Qué es |
|---|---|
| `VAPID_PUBLIC_KEY` | Clave pública (se entrega al navegador para suscribirse) |
| `VAPID_PRIVATE_KEY` | Clave privada (solo servidor) |
| `VAPID_SUBJECT` | `mailto:tu-correo-de-soporte` |
| `CRON_SECRET` | Secreto para autorizar los crons (cadena larga al azar) |

**Sin claves VAPID el push queda apagado** (`pushKeys()` devuelve `null`) y el resto —campanita, historial— sigue andando. Así se puede desplegar el código antes de tener las claves.

---

## 4. Backend

### 4.1 `src/lib/notifications.ts`

```ts
export type NotifKind = 'presupuesto_aceptado' | 'firma' | 'demorada' | 'novedades' | 'aviso' | /* …los que necesites */ string;

export const NOTIF_KEEP_DAYS = 90;     // se limpian en el cron
export interface NotifInput { shopId: number; userId?: number | null; kind: NotifKind; title: string; body?: string | null; url?: string | null }

/** Crea la notificación y manda el push. Nunca corta lo que la dispara. */
export async function notify(n: NotifInput): Promise<void> {
  try {
    await query('insert into notifications (shop_id, user_id, kind, title, body, url) values ($1,$2,$3,$4,$5,$6)',
      [n.shopId, n.userId ?? null, n.kind, n.title.slice(0, 140), n.body?.slice(0, 300) ?? null, n.url ?? null]);
    await pushToShop(n.shopId, n.userId ?? null, n.kind, { title: n.title.slice(0, 140), body: n.body?.slice(0, 300), url: n.url });
  } catch (e) { console.error('notificación', e instanceof Error ? e.message : e); }
}
```

Lectura (respeta `notif_off` y `notif_seen_at`):

```sql
select n.id, n.kind, n.title, n.body, n.url, n.created_at, (n.created_at > u.notif_seen_at) as unread
  from notifications n join users u on u.id = $2
 where n.shop_id = $1 and (n.user_id is null or n.user_id = $2)
   and not (n.kind = any(u.notif_off))
 order by n.created_at desc, n.id desc limit $3
```

«Marcar leídas»: `update users set notif_seen_at = now() where id = $1 and shop_id = $2`.

Se llama a `notify()` desde cada evento: presupuesto aceptado, firma por link, pre-ingreso nuevo, orden asignada, turno nuevo/cancelado, etc. Siempre con `shopId` de la **sesión o del registro** (nunca de un parámetro del navegador).

### 4.2 `src/lib/push.ts` (envío)

```ts
import * as webpush from 'web-push';

export function pushKeys() {
  const pub = (process.env.VAPID_PUBLIC_KEY ?? '').trim(), priv = (process.env.VAPID_PRIVATE_KEY ?? '').trim();
  if (!pub || !priv) return null;
  return { pub, priv, subject: (process.env.VAPID_SUBJECT ?? 'mailto:soporte@ejemplo.com').trim() };
}

export async function pushToShop(shopId: number, userId: number | null, kind: string, p: { title: string; body?: string | null; url?: string | null }) {
  const keys = pushKeys(); if (!keys) return;
  try {
    const subs = await query(
      `select s.id, s.endpoint, s.p256dh, s.auth from push_subscriptions s join users u on u.id = s.user_id and u.shop_id = s.shop_id
        where s.shop_id = $1 and ($2::int is null or s.user_id = $2) and not ($3 = any(u.notif_off)) limit 200`, [shopId, userId, kind]);
    if (!subs.length) return;
    webpush.setVapidDetails(keys.subject, keys.pub, keys.priv);
    const payload = JSON.stringify({ title: p.title, body: p.body ?? '', url: p.url ?? '/panel/notificaciones', tag: kind });
    const gone: number[] = [];
    await Promise.all(subs.map(async (s) => {
      try { await webpush.sendNotification({ endpoint: s.endpoint, keys: { p256dh: s.p256dh, auth: s.auth } }, payload, { TTL: 86400, timeout: 5000 }); }
      catch (e) { const code = (e as { statusCode?: number }).statusCode; if (code === 404 || code === 410) gone.push(s.id); }
    }));
    if (gone.length) await query('delete from push_subscriptions where shop_id = $1 and id = any($2::int[])', [shopId, gone]);
  } catch (e) { console.error('push', e instanceof Error ? e.message : e); }
}
```

Detalles que importan:
- **Respeta `notif_off`** también en el push (el usuario que apagó un tipo no recibe ni campanita ni celular).
- **Suscripciones muertas** (404/410) se borran solas.
- `tag: kind` hace que dos avisos del mismo tipo se reemplacen en vez de apilarse.
- **TTL 24 h**: si el celular está apagado, el aviso se entrega al prenderlo, pero no al día siguiente.

### 4.3 API (con sesión)

`/api/notificaciones` (todo `Cache-Control: private, no-store`):
- `GET` → `{ unread, items: [...] }` (las últimas 10). **Sin sesión: 401.**
- `POST` → marca leídas.

`/api/push`:
- `GET` → `{ ok, key }` con la clave pública (`ok:false` si el servidor no tiene claves).
- `POST` → guarda el dispositivo (`endpoint`, `keys.p256dh`, `keys.auth`). Validar: endpoint `https://`, largos máximos (800/200/100). `on conflict (endpoint) do update`. **Tope de dispositivos por usuario** (`PUSH_MAX_DEVICES_PER_USER = 5`): se borran los más viejos.
- `DELETE` → saca este dispositivo.

### 4.4 Preferencias por usuario

Lista de tipos con etiqueta y ayuda (`src/lib/notif-kinds.ts`):

```ts
export const NOTIF_OPTIONS = [
  { kind: 'novedades', label: 'Novedades del sistema', hint: 'Resumen diario de lo nuevo' },
  { kind: 'presupuesto_aceptado', label: 'Presupuesto aceptado', hint: 'El cliente aceptó desde el link' },
  // …
];
export const offFromChecked = (checked: string[]) => NOTIF_KINDS.filter((k) => !new Set(checked.filter((c) => NOTIF_KINDS.includes(c))).has(k));
```

La pantalla muestra una casilla por tipo (más «Activar todas / Desactivar todas»); al guardar se calcula la lista de **desactivados** (`offFromChecked`) y se guarda en `users.notif_off`. **Agregar un tipo nuevo = agregarlo a `NotifKind`, a `NOTIF_ICON` y a `NOTIF_OPTIONS`.**

---

## 5. Campanita (cliente)

`NotificationBell` (client component), montado dos veces en la navegación (`variant="bar"` en celular, `variant="side"` en PC).

Puntos clave de la implementación:

1. **Una sola consulta compartida** aunque haya dos campanitas en pantalla: el estado vive a nivel de módulo (`state`, `subs`, `timer`) y se comparte con un `Set` de suscriptores.
2. **Polling cada 45 s** (`POLL_MS`) a `/api/notificaciones`, **solo con la pestaña visible** (`document.visibilityState`), y una consulta extra al volver a mostrarla (`visibilitychange`).
3. **Sonido** (WebAudio, sin archivos): tres senoidales (880, 1320 y 1760 Hz) con envolvente que se apaga sola. Solo suena si llegó algo con id mayor al último visto (`lastId`) y no es la primera carga. Interruptor «Sonido» guardado en `localStorage` (`cdr-notif-sound`).
4. **Desbloqueo de audio**: los navegadores exigen un gesto del usuario; se crea el `AudioContext` en el primer `pointerdown`/`keydown`.
5. **Título de la pestaña**: `(3) Panel…` con el contador.
6. **Sesión vencida**: si el servidor responde **401**, la campanita muestra «!» en vez del número, el título pasa a `⚠ …` y al abrirla aparece el cartel «Tu sesión venció… Volver a entrar» (link a `/login?volver=<ruta actual>`). Los push del celular **siguen llegando** (no dependen de la cookie).
7. Cada ítem es un `<Link href={url}>`; «Marcar leídas» hace `POST` y pone todo en leído en memoria.

---

## 6. Push en el navegador

### 6.1 Service worker `public/sw.js` (solo avisos, **sin caché**)

```js
self.addEventListener('push', (event) => {
  let d = {};
  try { d = event.data ? event.data.json() : {}; } catch (e) { d = {}; }
  event.waitUntil(self.registration.showNotification(d.title || 'Mi sistema', {
    body: d.body || '', icon: '/icons/icon-192.png', badge: '/icons/icon-192.png',
    tag: d.tag || undefined, data: { url: d.url || '/panel/notificaciones' },
  }));
});
self.addEventListener('notificationclick', (event) => {
  event.notification.close();
  const raw = (event.notification.data && event.notification.data.url) || '/panel/notificaciones';
  // Pasa por /login?volver=: con sesión activa entra directo; si venció, pide la clave y después lleva al aviso.
  const url = raw.indexOf('/panel') === 0 ? '/login?volver=' + encodeURIComponent(raw) : raw;
  event.waitUntil(self.clients.matchAll({ type: 'window', includeUncontrolled: true }).then((list) => {
    for (const c of list) { if ('focus' in c) { c.navigate(url); return c.focus(); } }
    return self.clients.openWindow(url);
  }));
});
```

### 6.2 Botón «Activar en este dispositivo» (`PushToggle`)

Estados: `cargando · no_soportado · instalar · apagado · encendido · bloqueado · sin_servidor`.

Secuencia al activar:
1. `Notification.requestPermission()` (debe ser por un clic del usuario).
2. `GET /api/push` → clave pública.
3. `navigator.serviceWorker.register('/sw.js')` + `await navigator.serviceWorker.ready`.
4. `reg.pushManager.subscribe({ userVisibleOnly: true, applicationServerKey: base64ToBytes(key) })`.
5. `POST /api/push` con `sub.toJSON()` (`endpoint` + `keys`).

Casos especiales:
- **iPhone**: el push **solo funciona con la app instalada** en la pantalla de inicio (y abierta desde ese ícono). Si es iOS y no está instalada, el botón se reemplaza por la instrucción «Compartir → Agregar a pantalla de inicio».
- **Permiso bloqueado**: mensaje para habilitarlo desde los ajustes del navegador/teléfono.
- **Sin claves en el servidor**: mensaje «todavía no están habilitados».

### 6.3 Instalar como app (obligatorio para iPhone)

- `public/manifest.webmanifest` (`display: standalone`, `start_url: /panel`, íconos 180/192/512 + maskable) y `<link rel="manifest">` **escrito a mano en el `<head>`**.
- Etiquetas `apple-touch-icon` (120/152/167/180, PNG **opaco**) y `<meta name="apple-mobile-web-app-title|capable">` también a mano en el `<head>` del layout raíz (por `metadata` de Next en páginas dinámicas se envían tarde y iOS no las lee).
- `/sw.js` no debe cachearse agresivamente: el navegador lo vuelve a buscar al abrir; un cambio en el service worker se aplica en la próxima apertura de la app.
- Revisar la CSP: `worker-src 'self'` (o `default-src 'self'`) permite el service worker.

---

## 7. Sesión vencida: volver al aviso (`?volver=`)

Problema: tocar un aviso con la sesión vencida llevaba al login y se perdía el destino.

- El service worker abre `/login?volver=<ruta>`.
- La página de login: si **ya hay sesión** → `redirect(volver)`; si no, muestra el formulario con un campo oculto `volver` y el cartel «Tu sesión venció…».
- La acción de login, al terminar bien: `redirect(safeVolver(volver) ?? '/panel')`. El ingreso con llave de acceso hace lo mismo desde el cliente.
- **Seguridad** (`safeVolver`): solo rutas que empiecen con `/panel`, máx. 200 caracteres, sin `//`, sin `..`, sin saltos de línea. Cualquier otra cosa → `/panel`. Tiene test.

---

## 8. Cartel de bienvenida (primer ingreso)

Objetivo: que cada usuario, la primera vez, **instale la app, cree su llave de acceso y active las notificaciones**.

### 8.1 Datos
- Columna `users.welcome_seen_at` (nula = no lo vio).
- La sesión expone `welcome_seen` (`(u.welcome_seen_at is not null)`), sin consultas extra: va en la misma consulta que carga al usuario.

### 8.2 Layout del panel
```tsx
{!user.welcome_seen && <WelcomeModal accept={welcomeSeenAction}><WelcomeBody /></WelcomeModal>}
```

### 8.3 Contenido (`WelcomeBody`) — tres pasos
1. 🔑 **Entrá con tu huella o rostro**: «Creá una llave de acceso en este dispositivo y no escribís más la contraseña. La podés quitar cuando quieras.» → botón a `/panel/cuenta`.
2. 💻 **Instalá la aplicación**: «Se abre como una app, sin barra del navegador y desde el ícono de tu pantalla.»
   - Compu (Chrome o Edge): ícono de instalar al final de la barra de direcciones.
   - Android: menú ⋮ → «Instalar aplicación».
   - iPhone (Safari): botón Compartir → «Agregar a inicio».
3. 🔔 **Activá las notificaciones**: «Te avisamos de presupuestos aceptados, turnos, reparaciones demoradas y novedades del sistema, aunque lo tengas cerrado.» → incluye el `PushToggle` directamente.

### 8.4 Comportamiento (`WelcomeModal`)
- Es un `<dialog>` nativo con `showModal()`.
- **«Entendido»** → `welcomeSeenAction`: `update users set welcome_seen_at = coalesce(welcome_seen_at, now()) …` + `revalidatePath('/panel','layout')`. **No vuelve a aparecer.**
- **«Más tarde»** (o Esc) → solo lo oculta hasta recargar.
- No se muestra en `/panel/bienvenida` (esa página tiene el mismo contenido para consultarlo cuando quieran, desde el menú o desde la notificación).
- Cuidado de hidratación: no poner un `<dialog>` dentro de un `<p>` (error React #418); usar `<div>`.

### 8.5 Aviso a los usuarios que ya existen
Los usuarios activos que **no** van a ver el cartel de golpe reciben una notificación única que los lleva a `/panel/bienvenida`. Se manda desde el cron, **una sola vez**:

```ts
const first = await query(`insert into release_announced (id) values ('bienvenida-v1') on conflict do nothing returning id`);
if (first.length) await broadcast('aviso', { title: 'Activá la llave de acceso, la app y las notificaciones',
  body: 'Tocá para ver cómo entrar con tu huella, instalar la app y recibir avisos de tus reparaciones.', url: '/panel/bienvenida' });
```
Se «reserva» primero (insert … on conflict) y recién después se manda: si el cron corre dos veces, la segunda no repite.

---

## 9. Crons (Vercel)

`vercel.json`:
```json
{
  "regions": ["iad1"],
  "crons": [
    { "path": "/api/cron/respaldo",  "schedule": "17 6 * * *" },
    { "path": "/api/cron/novedades", "schedule": "5 12 * * *" }
  ]
}
```
`5 12 * * *` UTC = **09:05 de Argentina** (Argentina no tiene horario de verano). Vercel llama con `Authorization: Bearer <CRON_SECRET>`; el endpoint compara con `timingSafeEqual`:

```ts
export function cronAuthorized(req: Request) {
  const secret = process.env.CRON_SECRET;
  const got = Buffer.from(req.headers.get('authorization') ?? ''), want = Buffer.from(`Bearer ${secret ?? ''}`);
  return !!secret && got.length === want.length && timingSafeEqual(got, want);
}
```

El cron de las 9:05 hace, **todo idempotente**:
1. **Avisos agrupados por cuenta** (`runReminders`): una notificación por cuenta y tipo (no una por orden): demoradas (> 7 días o fecha vencida), equipos listos sin retirar (> 7 días), presupuestos sin respuesta (> 2 días), garantías por vencer (≤ 7 días). **No se repiten antes de 3 días.** Si hay una sola orden, el aviso apunta a esa orden; si hay varias, al listado. Umbrales en `constants.ts` (`REMINDER`).
2. **Agenda del día**: una notificación por cuenta con los turnos de hoy.
3. **Pregunta de vacaciones** por temporada.
4. **Bienvenida** (una sola vez, ver 8.5).
5. **Novedades del sistema** (ver sección 10).
6. Limpieza: notificaciones de más de 90 días.

Las tablas que crecen solas siempre necesitan limpieza periódica.

---

## 10. Novedades del sistema (un solo aviso por día)

- El contenido vive **en el repo**: `src/content/novedades.ts` (lista de versiones con `id`, `version`, `date`, `title`, `summary`, `items` con texto e imagen WebP, y `announce: true` si debe avisarse). Imágenes en `public/novedades/` con hash en el nombre (cacheo largo).
- Página `/panel/novedades` (solo con sesión) las muestra con fecha y capturas.
- **Regla**: lo que sale hoy se avisa **mañana** a las 9:05 (`pendingNews`: `announce && date < hoy && no avisada`). Si salieron varias versiones, se manda **una sola** notificación («3 novedades en Repa Center») con los títulos (`newsMessage`).
- Idempotencia: se «reservan» los ids en `release_announced` antes de mandar.
- En cada entrega: sumar la entrada arriba con `announce: true`, fecha de hoy (hora argentina) y capturas **con datos de demostración**, nunca de clientes reales.

---

## 11. Avisos del dueño de la plataforma

Pantalla `/panel/talleres/avisos` (solo `is_owner`):
- Título (80), mensaje (280), link interno opcional (solo rutas internas; validado con `safeInternalLink`).
- **Destino**: «A todos» o «Solo a los que elija» con una **lista de cuentas con buscador** (nombre o ciudad), cantidad de usuarios activos de cada una, «Elegir los N que se ven» y «Quitar todos».
- Casilla de confirmación obligatoria. Si eligió «solo a los que elija» y no marcó ninguna → error, no manda nada.
- `broadcast(kind, payload, only?)` recorre las cuentas de a 5 en paralelo llamando a `notify()` (campanita + push). Los ids que no existan se ignoran. Tope: 1000.
- Se registra en la auditoría (`plataforma.aviso-general` / `plataforma.aviso-talleres`, con los ids elegidos).
- Importante: el sistema **no registra quién abrió** un aviso; no se puede filtrar «los que no lo vieron». Se eligen a mano.

---

## 12. Seguridad y costos (lo que no hay que olvidar)

- **Aislamiento multi-cuenta**: toda consulta filtra por `shop_id` de la sesión; el push solo llega a suscripciones de esa cuenta.
- Endpoints de campanita y push **requieren sesión** y responden `Cache-Control: private, no-store`.
- Validar todo lo que entra a `POST /api/push` (tipo, largo, `https://`).
- Claves VAPID y `CRON_SECRET` **solo en variables de entorno**; comparar el secreto con `timingSafeEqual`.
- Costos: polling cada 45 s **solo con pestaña visible**, una sola consulta compartida por pestaña; `limit` en toda lista; pool de `pg` chico (`max: 3`).
- Los avisos agrupados evitan llenar de notificaciones: una por cuenta y tipo, no una por registro.
- Texto del push: título ≤ 140, cuerpo ≤ 300 caracteres.

---

## 13. Checklist para llevarlo a otro sistema

1. [ ] Tablas y columnas de la sección 2 (más `shop_id`/tenant equivalente).
2. [ ] `npm i web-push` y generar claves VAPID; cargar `VAPID_*` y `CRON_SECRET` en el hosting.
3. [ ] `notifications.ts` (`notify`, listar, marcar leídas, preferencias) y `push.ts`.
4. [ ] `/api/notificaciones` y `/api/push` con sesión y sin caché.
5. [ ] Lista de tipos (`NotifKind`, íconos, `NOTIF_OPTIONS`) y pantalla de preferencias.
6. [ ] `NotificationBell` en la navegación (celular y PC) con polling, sonido y manejo de 401.
7. [ ] `public/sw.js`, manifiesto, íconos `apple-touch-icon` y etiquetas escritas a mano en el `<head>`.
8. [ ] `PushToggle` (con el caso iPhone «instalar primero»).
9. [ ] Login con `?volver=` y `safeVolver` (con tests).
10. [ ] Cartel de bienvenida: `welcome_seen_at`, `WelcomeModal` + `WelcomeBody` (llave de acceso, instalar la app, activar notificaciones), acción «Entendido» y página `/…/bienvenida`.
11. [ ] Cron diario protegido con `CRON_SECRET`: avisos agrupados, aviso único de bienvenida a los usuarios existentes, novedades y limpieza.
12. [ ] Pantalla del dueño para avisos a todos / a cuentas elegidas, con confirmación y auditoría.
13. [ ] Llamar a `notify()` en cada evento del negocio que quieras avisar.
14. [ ] Probar: (a) campanita con dos pestañas, (b) push con la app cerrada en Android y PC, (c) iPhone con la app instalada, (d) sesión vencida → tocar un aviso → login → llega a la pantalla, (e) cron dos veces seguidas (la segunda no manda nada), (f) una cuenta no ve ni recibe nada de otra.

## 14. Problemas típicos

| Síntoma | Causa probable |
|---|---|
| No llega push en iPhone | La app no está instalada en la pantalla de inicio, o se abrió desde Safari y no desde el ícono |
| El botón dice «todavía no están habilitados» | Faltan `VAPID_*` en el servidor (o no se redeployó después de cargarlas) |
| La campanita no suena | El navegador exige un toque previo; o el interruptor «Sonido» está apagado |
| La campanita muestra «!» | La sesión venció: volver a entrar (los push del celular siguen llegando) |
| El push llega con la sesión vencida pero el aviso no abre la pantalla | Falta el paso `?volver=` del service worker y del login |
| Se repite el aviso del cron | Falta reservar primero en `release_announced` (insert … on conflict) antes de mandar |
| Dos notificaciones iguales en el celular | Falta `tag` en el push (el mismo tipo debería reemplazarse) |
