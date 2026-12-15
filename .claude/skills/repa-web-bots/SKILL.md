---
name: repa-web-bots
description: "Bloqueador inteligente de bots e IA en las webs de Alberto: bloquear el entrenamiento de modelos y el scraping sin perder Google, las búsquedas con IA (ChatGPT, Claude, Perplexity) ni los agentes y MCP que entran a pedido. robots.txt por familias de bots, verificación de IP de los bots que dicen ser conocidos, puntaje de sospecha con decaimiento y respuesta escalonada (429, desafío, bloqueo temporal), honeypot, límites de velocidad, API/MCP con token y contenido valioso detrás de login. Usar al crear una web, tocar robots.txt, el middleware o el firewall, o al decidir qué bots dejar pasar."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-bots). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Bloqueador inteligente de bots e IA

**Idea central:** no se bloquea «la IA». Se bloquea **al que entrena modelos con mi contenido sin darme nada a cambio** y **al que se comporta como scraper**, se llame como se llame. Los buscadores, las IAs que me citan y los agentes que entran a pedido de una persona real **pasan**.

Toda web nueva de Alberto nace con esto. La receta completa (tablas de user-agents, señales y puntos, listas de IP, implementación por plataforma) está en `referencia.md`, en esta misma carpeta. Acá van las reglas que no se negocian.

## Las tres familias
| Familia | Qué hace | Acción |
|---|---|---|
| **Entrenamiento** (`GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, `Meta-ExternalAgent`, `Bytespider`) | Descarga páginas para entrenar modelos; no manda tráfico | **Bloquear** |
| **Búsqueda / indexado** (`Googlebot`, `Bingbot`, `Applebot`, `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`) | Indexa para citarme con link | **Permitir siempre** |
| **A pedido del usuario** (`ChatGPT-User`, `Claude-User`, `Perplexity-User`, agentes y MCP) | Entra en vivo porque una persona lo pidió | **Permitir**, con límite suave |

`Googlebot` y `Bingbot` no se pueden separar de sus IAs (AI Overviews, Copilot): **se permiten siempre**. `Amazonbot`: mixto, se permite con límite salvo que no se venda por ahí. La tabla se **revisa cada 3 a 6 meses**: aparecen bots nuevos y otros se dan de baja.

## Qué se hace según el tipo de sitio
- **Tienda o servicio:** bloquear entrenamiento, permitir todo lo demás.
- **Vende contenido** (cursos, academia, guías pagas): además, **todo lo que está detrás del login o del pago se cierra para todos los bots**, incluidos los de búsqueda. Lo público (landing, temario) queda abierto. Videos con URL firmada.
- **Herramienta interna o sistema cerrado** (panel, KBenLinea, sitios ocultos): `Disallow: /` para todos, `noindex` y autenticación. No hay nada que ganar con visibilidad.
- **API o MCP propio:** no se gobierna con robots.txt sino con **token** (ver más abajo).

## Las tres capas
1. **robots.txt (el pedido educado).** Entrenamiento: `Disallow: /`. Búsqueda y a pedido: `Allow: /` salvo las rutas privadas (`/admin/`, `/api/`, `/cuenta/`, `/checkout/`, las que tenga cada sistema). Resto: igual, más `/trampa-bots/`. Con `Sitemap:`. Las empresas grandes lo respetan; **los scrapers malos no**, por eso hay más capas.
2. **Verificar que el bot es quien dice ser.** Cualquiera puede escribir `User-Agent: Googlebot`. Si un pedido dice ser un bot conocido, se **verifica la IP** (DNS inverso + directo para Google, Bing y Apple; listas JSON oficiales de rangos para OpenAI, Anthropic y Perplexity). Si no coincide: **impostor, bloqueo directo**. Las listas se descargan **una vez por día** y se cachean; el DNS inverso, 24 h por IP. **Las URLs de las listas se confirman en la documentación oficial antes de implementar**: cambian. Si el sitio está detrás de Cloudflare o Vercel Firewall, se usa su modo de «bots verificados» en vez de reimplementarlo.
3. **Puntaje de sospecha con decaimiento** (el corazón). Cada visitante (IP, o rango /24 en IPv4 y /64 en IPv6) suma puntos por señales (impostor +100, bot de entrenamiento que ignora robots.txt +100, entró al honeypot +80, más de 60 páginas por minuto +30, más de 300 por hora +25, recorre URLs en secuencia +25, pide HTML sin nunca CSS/JS/imágenes +20, datacenter sin ser bot verificado +15, user-agent de herramienta de scraping +20, sin `Accept-Language` ni cookies tras 5 páginas +10, muchos 404 seguidos +15). Los puntos **bajan solos** (10 cada 10 minutos sin actividad sospechosa).
   | Puntaje | Respuesta |
   |---|---|
   | 0–29 | Normal |
   | 30–59 | `429` con `Retry-After: 60` |
   | 60–99 | Desafío (JS / Turnstile); si lo pasa, vuelve a 20 |
   | 100+ | `403` temporal: 1 h, 6 h, 24 h según reincidencia (memoria de 7 días) |
   **Nunca bloqueo permanente automático**: los permanentes se ponen a mano, revisando los logs.

## Quién nunca entra al puntaje
Bots **verificados** de búsqueda y a pedido (solo límite de velocidad amplio); usuarios **logueados**; clientes de **API/MCP con token válido** (límite por token); **IPs propias** (taller, casa, servidores) en lista blanca.

## Reglas de oro
- **A un bot bueno solo se le responde `429`, nunca `403`.** Un 403 sostenido puede hacer que Google o un buscador de IA desindexe la página.
- **Nunca confiar solo en el user-agent.**
- **Límites base:** visitante anónimo 120 req/min (con assets); bot de búsqueda verificado 600 req/min; bot a pedido verificado 300 req/min por rango de IP (comparten IPs entre muchos usuarios); token de API/MCP según su plan (ej. 60 req/min).
- **Honeypot:** ruta `/trampa-bots/` con `Disallow` en robots.txt y un link en el pie con `rel="nofollow"`, oculto con CSS y texto neutro. Los bots buenos no entran, los humanos no lo ven; quien entra suma +80. No usarlo en páginas servidas sin CSS (emails, AMP).
- **API y MCP propios:** autenticación con `Authorization: Bearer …`; sin token, **`401`** (no 403); límite **por token**, no por IP; `/api/*` y `/mcp/*` **fuera** del middleware de puntaje. Si quiero que agentes de terceros lean el catálogo ordenado: un endpoint público de solo lectura (`/api/catalogo` o un `llms.txt`) con su propio límite.
- **Lo muy valioso ni siquiera va en el HTML público:** precios mayoristas solo para usuarios logueados (coincide con ELCLON); listas completas de compatibilidades mostradas como un buscador que devuelve de a uno, no como tabla entera; fotos propias con marca de agua discreta; contenido de cursos detrás de login.
- **Lo público sí lo leen las IAs:** fichas, descripciones, guías gratuitas. Es lo que hace que me citen y me lleguen clientes (`repa-web-seo`).
- **Cada bloqueo se registra** (IP, user-agent, puntaje, motivo) para revisar falsos positivos. Nunca se guardan datos personales de más ni el contenido de los pedidos.

## Cómo conviven con otras reglas
- **`repa-web-seo`:** manda esta guía en qué bots dejar pasar (entrenamiento bloqueado). Sigue valiendo todo lo demás: los bots de búsqueda y a pedido tienen que recibir `200`, el contenido tiene que estar en el HTML del servidor.
- **`repa-web-ratas`:** es otra cosa (intentos de login). No bloquea bots buenos ni los suma al puntaje.
- **`repa-web-panel`:** el panel va siempre fuera de lo público, con `noindex` y rotativo; esta guía no lo expone.
- **`repa-web-buscador`:** el endpoint de sugerencias es público y tiene su propio límite; entra en el puntaje como cualquier otra ruta HTML/JSON pública.
- **`repa-web-mantenimiento`:** con el cartel de mantenimiento, los bots buenos reciben `503` (no 403) para no perder el posicionamiento.

## Implementación por plataforma
- **Vercel:** `robots.txt` en `/public` o `app/robots.ts`; Firewall con Bot Protection y la regla administrada **AI Bots** en modo personalizado (solo bloquear entrenamiento); `middleware` con contador en Redis/KV (excluye `/_next/*`, assets, `/api/*`, `/mcp/*`).
- **Cloudflare:** AI Crawl Control bloqueando por bot solo el entrenamiento; Bot Fight Mode con «Verified bots: Allow»; Rate Limiting con los valores de arriba; regla WAF que saltea el resto cuando `cf.client.bot`; Turnstile para el desafío.
- **WooCommerce / WordPress:** `robots.txt` desde el plugin de SEO y el sitio detrás de Cloudflare (alcanza el plan gratis).

## Pruebas obligatorias (cada falla se vuelve un test)
- `robots.txt` bloquea `GPTBot`, `ClaudeBot`, `CCBot`… y deja `Googlebot`, `OAI-SearchBot`, `Claude-SearchBot` y `PerplexityBot`.
- `User-Agent: Googlebot` desde una IP que no es de Google: bloqueado. Desde una IP verificada: `200`.
- Un bot bueno verificado que supera su límite recibe `429`, **jamás `403`**.
- Un cliente normal con 100 pedidos en una ráfaga corta no queda bloqueado; los puntos bajan con el tiempo.
- Entrar a `/trampa-bots/` suma puntos; el link no se ve en pantalla y no tiene texto raro para lectores de pantalla.
- `/api/*` y `/mcp/*` sin token dan `401`, con token válido no entran al puntaje.
- Un usuario logueado y una IP de la lista blanca nunca se bloquean.
- Un bloqueo escala 1 h → 6 h → 24 h con la reincidencia y se registra.
- Search Console: después de activarlo, las páginas rastreadas por Googlebot no bajan.

## Monitoreo
Una vez por semana: las 20 IPs más bloqueadas, los user-agents más vistos y los `429` a bots verificados. Si un bot bueno recibe `429` seguido, se sube su límite; si un cliente real se queja, se revisa su IP, se agrega a la lista blanca y se ajusta la señal que lo marcó.

## Errores típicos al copiarlo
1. Confiar en el user-agent sin verificar la IP.
2. Responder `403` a un bot bueno.
3. Bloquear todo lo que dice «IA»: se pierde la visibilidad en ChatGPT, Claude o Perplexity.
4. Bloqueo permanente automático por una sola señal.
5. Meter `/api/*` y `/mcp/*` en el puntaje: se rompen los agentes y las integraciones.
6. Dejar precios mayoristas o listas completas en el HTML público.
7. No registrar los bloqueos: no se pueden revisar los falsos positivos.
8. No confirmar las URLs de las listas de IP en la documentación oficial.

## Checklist rápido
- [ ] robots.txt con entrenamiento bloqueado y búsqueda permitida
- [ ] Verificación de IP de bots conocidos (impostor = bloqueo)
- [ ] Puntaje con decaimiento y respuesta escalonada
- [ ] Honeypot activo
- [ ] `/api/*` y `/mcp/*` con token y fuera del puntaje
- [ ] Bots buenos solo reciben `429`, nunca `403`
- [ ] Contenido valioso detrás de login
- [ ] Logs de bloqueos y revisión semanal
