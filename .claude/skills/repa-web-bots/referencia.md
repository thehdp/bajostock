# Bloqueador inteligente de bots e IA

Guía para proteger el contenido de mis sitios contra el scraping **sin perder** visibilidad en Google, en las búsquedas con IA (ChatGPT, Claude, Perplexity) ni el acceso de herramientas MCP / agentes que entran a pedido de un usuario.

> Idea central: no se bloquea "la IA". Se bloquea **el que entrena modelos con mi contenido sin darme nada a cambio** y **el que se comporta como scraper**, sin importar cómo se llame.

---

## 1. Las tres familias de bots de IA

| Familia | Qué hace | ¿Me beneficia? | Acción por defecto |
|---|---|---|---|
| **Entrenamiento** | Descarga páginas para entrenar modelos futuros | No (no manda tráfico) | **Bloquear** |
| **Búsqueda / indexado** | Indexa para citar mi sitio con link en respuestas de IA | Sí (manda visitas) | **Permitir** |
| **A pedido del usuario** | Entra en tiempo real cuando alguien pide "mirá esta página" (incluye MCP / agentes) | Sí (es un cliente real detrás) | **Permitir** con límite suave |

### Tabla de user-agents

| User-agent | Empresa | Familia | Acción |
|---|---|---|---|
| `Googlebot` | Google | Buscador + AI Overviews | **Permitir siempre** (no se puede separar) |
| `Google-Extended` | Google | Entrenamiento Gemini | Bloquear |
| `Bingbot` | Microsoft | Buscador (alimenta Copilot y ChatGPT) | **Permitir siempre** |
| `GPTBot` | OpenAI | Entrenamiento | Bloquear |
| `OAI-SearchBot` | OpenAI | Búsqueda ChatGPT | Permitir |
| `ChatGPT-User` | OpenAI | A pedido | Permitir |
| `ClaudeBot` | Anthropic | Entrenamiento | Bloquear |
| `Claude-SearchBot` | Anthropic | Búsqueda Claude | Permitir |
| `Claude-User` | Anthropic | A pedido | Permitir |
| `PerplexityBot` | Perplexity | Búsqueda | Permitir |
| `Perplexity-User` | Perplexity | A pedido | Permitir |
| `Applebot` | Apple | Buscador Siri/Spotlight | Permitir |
| `Applebot-Extended` | Apple | Entrenamiento | Bloquear |
| `CCBot` | Common Crawl | Dataset de entrenamiento | Bloquear |
| `Meta-ExternalAgent` | Meta | Entrenamiento | Bloquear |
| `Bytespider` | ByteDance | Entrenamiento (suele ignorar robots.txt) | Bloquear en firewall |
| `Amazonbot` | Amazon | Mixto (Alexa) | Permitir con límite, o bloquear si no vendés por ahí |
| `anthropic-ai`, `Claude-Web` | Anthropic | Obsoletos | No hace falta listarlos |

**Cuándo cambiar el default:**
- Si el sitio es una **tienda** o un **servicio** → bloquear entrenamiento, permitir todo lo demás (configuración de abajo).
- Si el sitio vende **contenido** (cursos, academia, guías pagas) → además bloquear todo lo que esté detrás del login/paywall para *todos* los bots, incluidos los de búsqueda. Lo público (landing, temario) se deja abierto.
- Si es una **herramienta interna** o un panel → `Disallow: /` para todos y autenticación obligatoria. Ahí no hay nada que ganar con visibilidad.
- Si es una **API / MCP propio** → no se gobierna con robots.txt sino con tokens (ver sección 5).

---

## 2. Capa 1 — robots.txt (el pedido educado)

Lo respetan las empresas grandes. **No frena a los scrapers maliciosos**, por eso hay capas 2 y 3.

```txt
# ===== Entrenamiento: NO =====
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: Google-Extended
User-agent: Applebot-Extended
User-agent: CCBot
User-agent: Meta-ExternalAgent
User-agent: Bytespider
Disallow: /

# ===== Búsqueda con IA y accesos a pedido: SÍ =====
User-agent: OAI-SearchBot
User-agent: ChatGPT-User
User-agent: Claude-SearchBot
User-agent: Claude-User
User-agent: PerplexityBot
User-agent: Perplexity-User
Allow: /
Disallow: /admin/
Disallow: /api/
Disallow: /cuenta/
Disallow: /checkout/

# ===== Buscadores y resto =====
User-agent: *
Allow: /
Disallow: /admin/
Disallow: /api/
Disallow: /cuenta/
Disallow: /checkout/
Disallow: /trampa-bots/      # honeypot, ver sección 4

Sitemap: https://MIDOMINIO.com/sitemap.xml
```

Ajustar las rutas privadas a cada sistema.

---

## 3. Capa 2 — Verificar que el bot es quien dice ser

Cualquier scraper puede poner `User-Agent: Googlebot`. **Nunca confiar solo en el user-agent.**

Regla: si un request dice ser un bot conocido, se verifica la IP. Si la IP no coincide → es un impostor → **bloqueo directo** (es la señal más clara de scraping que existe).

### Métodos de verificación

| Bot | Cómo verificar |
|---|---|
| Googlebot | DNS inverso de la IP termina en `googlebot.com` o `google.com`, y el DNS directo vuelve a la misma IP. También hay lista JSON de rangos de IP publicada por Google. |
| Bingbot | DNS inverso termina en `search.msn.com` + DNS directo. |
| OpenAI (GPTBot, OAI-SearchBot, ChatGPT-User) | Listas JSON de rangos IP publicadas por OpenAI (una por bot). |
| Anthropic (ClaudeBot, Claude-SearchBot, Claude-User) | Lista JSON de IPs publicada por Anthropic (`claude.com/crawling/bots.json`). |
| Perplexity | Listas JSON de rangos IP publicadas por Perplexity. |
| Applebot | DNS inverso termina en `applebot.apple.com`. |

> Antes de implementar, **confirmar las URLs vigentes de cada lista JSON** en la documentación oficial de cada empresa: cambian con el tiempo.

### Implementación recomendada
- Descargar las listas de IP **una vez por día** (cron) y guardarlas en caché (KV / Edge Config / Redis).
- Resultado del DNS inverso: cachear 24 h por IP.
- Si se usa **Cloudflare** o **Vercel Firewall**, ya traen un modo de "bots verificados": usarlo en lugar de reimplementarlo.

---

## 4. Capa 3 — Regla dinámica por puntaje (el corazón del sistema)

En vez de bloquear por una sola señal (lo que genera falsos positivos), cada visitante (IP o rango /24 en IPv4, /64 en IPv6) acumula **puntos de sospecha** en una ventana deslizante. Los puntos **bajan solos con el tiempo**, así que un usuario normal que tuvo un pico nunca queda bloqueado para siempre.

### Quién NO entra al puntaje
1. Bots **verificados** de la familia "búsqueda", "a pedido" y buscadores → solo límite de velocidad amplio (sección 4.3).
2. Usuarios **logueados** en el sistema.
3. Clientes del **MCP / API con token válido** → límite por token (sección 5).
4. IPs propias (taller, casa, servidores propios) en lista blanca.

### 4.1 Señales y puntos

| Señal | Puntos | Por qué |
|---|---|---|
| Dice ser bot conocido pero la IP no verifica | **+100** (bloqueo inmediato) | Impostor seguro |
| Bot de entrenamiento que ignora robots.txt | **+100** | Viola la regla explícita |
| Entró a `/trampa-bots/` (honeypot) | **+80** | Solo llega quien ignora robots.txt y sigue links invisibles |
| Más de 60 páginas HTML por minuto | +30 | Ningún humano navega así |
| Más de 300 páginas HTML por hora | +25 | Scraping lento pero sostenido |
| Recorre URLs en secuencia (`?page=1,2,3…`, `/producto/1001,1002…`) | +25 | Enumeración típica |
| Pide HTML pero nunca CSS, JS ni imágenes | +20 | Navegadores reales cargan todo |
| IP de datacenter (AWS, GCP, Azure, Hetzner, OVH, DigitalOcean) sin ser bot verificado | +15 | Los clientes reales navegan desde ISPs residenciales o móviles |
| User-agent vacío, `python-requests`, `curl`, `wget`, `scrapy`, `Go-http-client`, `HeadlessChrome` | +20 | Herramientas de scraping |
| Sin `Accept-Language` ni cookies después de 5 páginas | +10 | Cliente no-navegador |
| Muchos 404 seguidos (prueba de rutas) | +15 | Escaneo |

### 4.2 Umbrales y respuesta escalonada

| Puntaje | Respuesta |
|---|---|
| 0 – 29 | Normal |
| 30 – 59 | **Frenar**: respuesta `429 Too Many Requests` con `Retry-After: 60`. Un humano casi nunca lo ve; un scraper se enlentece. |
| 60 – 99 | **Desafío**: challenge JS / Turnstile. Si lo pasa, se resetea a 20 puntos. |
| 100+ | **Bloqueo temporal** con `403`: 1 h la primera vez, 6 h la segunda, 24 h la tercera (escalamiento por reincidencia, memoria de 7 días). |

**Decaimiento:** restar 10 puntos cada 10 minutos sin actividad sospechosa. Nunca bloqueo permanente automático: los permanentes se ponen a mano después de revisar los logs.

### 4.3 Límites de velocidad base (para todos, incluidos los bots buenos)

| Tipo de cliente | Límite |
|---|---|
| Visitante anónimo | 120 req/min (contando assets) |
| Bot de búsqueda verificado | 600 req/min — si se pasa, `429`, **nunca 403** |
| Bot "a pedido" verificado (ChatGPT-User, Claude-User, Perplexity-User) | 300 req/min por rango de IP — muchos usuarios comparten esas IPs, por eso el límite es alto |
| Token de MCP / API | según plan del token (ej. 60 req/min) |

> Regla de oro: **a un bot bueno solo se le responde 429, nunca 403.** Un 403 sostenido puede hacer que Google o un buscador de IA desindexe la página.

### 4.4 El honeypot

- Crear la ruta `/trampa-bots/` con `Disallow` en robots.txt.
- Poner un link en el footer con `rel="nofollow"`, oculto con CSS (`position:absolute; left:-9999px`), con texto neutro.
- Los bots buenos no entran (respetan robots.txt). Los humanos no lo ven. Quien entra → +80.
- **No** usar el honeypot en páginas que se sirvan sin CSS (emails, AMP).

---

## 5. MCP, APIs y agentes propios

Mis endpoints MCP / API **no se protegen con robots.txt ni por puntaje de navegación**, porque por diseño los llaman máquinas.

- Autenticación con **token** (header `Authorization: Bearer …`). Sin token → `401`, no `403`.
- Límite de velocidad **por token**, no por IP (los clientes MCP pueden salir de IPs de nube).
- Rutas separadas: `/api/*` y `/mcp/*` excluidas del middleware de scoring.
- Si quiero que agentes de terceros lean mi catálogo de forma ordenada: ofrecer un endpoint público de solo lectura (ej. `/api/catalogo` o un `llms.txt`) con su propio límite, en vez de dejar que scrapeen el HTML.

---

## 6. Qué contenido proteger más

Aunque todo lo anterior esté activo, lo que es **muy valioso** conviene que ni siquiera esté en el HTML público:

- **Precios mayoristas** → solo para usuarios logueados.
- **Listas de compatibilidades completas** (glass, conectores, etc.) → mostrar un buscador que devuelve resultados de a uno, no la tabla entera en una página.
- **Fotos propias** → marca de agua discreta.
- **Contenido de cursos** → detrás de login, videos con URLs firmadas (Bunny Stream ya lo soporta).

Lo público (fichas de producto, descripciones, guías gratuitas) conviene que **sí** lo lean los buscadores de IA: es lo que hace que me citen y me lleguen clientes.

---

## 7. Implementación según la plataforma

### Sitios en Vercel
1. `robots.txt` en `/public` (o `app/robots.ts` en Next.js).
2. **Vercel Firewall** → activar Bot Protection y la regla administrada de **AI Bots** en modo personalizado (bloquear solo los de entrenamiento).
3. Regla dinámica en `middleware.ts` con contador en Upstash Redis / Vercel KV:
   - Excluir `/_next/*`, assets, `/api/*`, `/mcp/*`.
   - Leer IP (`x-forwarded-for` / `request.ip`), user-agent y headers.
   - Verificar bot contra listas cacheadas.
   - Sumar puntos según la tabla 4.1, aplicar decaimiento, responder según 4.2.
4. Logs: guardar cada bloqueo (IP, UA, puntaje, motivo) para revisar falsos positivos.

### Sitios detrás de Cloudflare
1. AI Crawl Control → bloquear por bot solo los de entrenamiento.
2. Bot Fight Mode / Super Bot Fight Mode → "Verified bots: Allow".
3. Rate Limiting Rules con los valores de 4.3.
4. WAF custom rule: `cf.client.bot` (verificado) → saltear el resto de reglas.
5. Turnstile para el nivel "desafío".

### Tienda en WooCommerce / WordPress (si aplica)
- robots.txt desde el plugin de SEO.
- Poner el sitio detrás de Cloudflare (plan gratis alcanza) y aplicar la sección anterior: es más eficiente que un plugin de seguridad en PHP.

---

## 8. Monitoreo y ajuste

- Revisar una vez por semana: top 20 IPs bloqueadas, top user-agents, cantidad de 429 a bots verificados.
- Si aparecen bots buenos con 429 frecuentes → subir su límite.
- Si un cliente real se queja → revisar su IP en los logs, agregar a lista blanca, ajustar la señal que lo marcó.
- Revisar Google Search Console → "Estadísticas de rastreo": si caen las páginas rastreadas después de activar el sistema, algo está bloqueando a Googlebot.
- Actualizar la tabla de user-agents cada 3–6 meses: aparecen bots nuevos y otros se dan de baja.

---

## 9. Checklist rápido

- [ ] robots.txt con entrenamiento bloqueado y búsqueda permitida
- [ ] Verificación de IP de bots conocidos (impostor = bloqueo)
- [ ] Middleware de puntaje con decaimiento y respuesta escalonada
- [ ] Honeypot activo
- [ ] `/api/*` y `/mcp/*` con token y fuera del scoring
- [ ] Bots buenos solo reciben 429, nunca 403
- [ ] Contenido valioso detrás de login
- [ ] Logs de bloqueos + revisión semanal
