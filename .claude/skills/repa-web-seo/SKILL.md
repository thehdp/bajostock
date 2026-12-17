---
name: repa-web-seo
description: "SEO y GEO de las webs de Alberto: que Google y las IAs (ChatGPT, Gemini, Perplexity, Claude, AI Overviews) encuentren, entiendan, valoren y citen la web. Indexación, bots de IA en robots.txt, sitemap, estructura de páginas por servicio, H1/H2, JSON-LD, títulos y descripciones, contenido propio, autor, enlazado interno, SEO local. Usar al crear páginas públicas, textos, títulos, estructura del sitio o al trabajar posicionamiento."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-seo). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# SEO y GEO

Todas las webs son indexables por Google y por las IAs, salvo que Alberto pida lo contrario (ver `repa-web-panel`).
Para revisar una web ya hecha, usá la guía `repa-web-auditoria`.
Para escribir un artículo o una guía del blog, seguí `articulos.md` (en esta misma carpeta). Para los textos de venta, `repa-web-marketing`.

## La idea de fondo
- **Buen SEO es buen GEO.** Lo que hace que Google te posicione es, en un ~80 %, lo mismo que hace que una IA te cite. No hay trucos: texto oculto para IAs, "prompt injection" o páginas armadas solo para robots no funcionan y son un riesgo. "GEO", "AEO" o "LLMO" son nombres nuevos para lo mismo.
- **El objetivo cambió:** ya no alcanza con estar primero; hay que **ser citado y recomendado** por la IA. Con resumen de IA en Google, la gente hace mucho menos clic, pero aparecer como fuente construye marca y el cliente vuelve cuando quiere comprar.
- **Negocio primero:** importan las búsquedas de quien quiere comprar o contratar ("cambio de pantalla Samsung A54 Rosario precio"), no las de curiosos. Cada decisión de SEO se mide en clientes, no en visitas.
- Las IAs desarman cada pregunta en muchas subpreguntas específicas. Una página que responde bien una intención concreta puede ser citada aunque no esté primera en Google para la palabra general.

## Paso 0: qué busca el cliente
- Antes de escribir, armá el mapa de búsquedas del negocio por intención: **me informo** ("¿por qué no carga mi celular?") → **comparo** ("cuánto sale cambiar el pin de carga") → **quiero contratar** ("cambio de pin de carga en Rosario"). Las de contratar van primero.
- **Cada servicio, producto o categoría tiene su propia página**, con su URL. Nunca un catálogo genérico donde el cliente tiene que buscar. Si alguien busca un servicio concreto, tiene que caer en la página de ese servicio.
- Negocio local: página por servicio + ciudad o zona cuando tenga sentido.
- **Una intención = una página.** Dos páginas que compiten por lo mismo (canibalización, mucho texto parecido) se unifican o se diferencian.

## Paso 1: que te encuentren
- La web tiene que estar indexada: probá `site:dominio` en Google y revisá Search Console.
- **Search Console** desde el primer deploy, con el sitemap enviado (es acción de Alberto: pasarle los pasos).
- **robots.txt** permite a los buscadores y a los bots de IA de búsqueda y a pedido, y **bloquea los de entrenamiento** (guía `repa-web-bots`, que manda en esto):
  - de búsqueda en vivo (se permiten): `OAI-SearchBot`, `Claude-SearchBot`, `PerplexityBot`;
  - a pedido del usuario (se permiten): `ChatGPT-User`, `Claude-User`, `Perplexity-User`;
  - de entrenamiento (se bloquean): `GPTBot`, `ClaudeBot`, `Google-Extended`, `Applebot-Extended`, `CCBot`, `Meta-ExternalAgent`, `Bytespider`.
- **Que no bloquee nada más a los que sí se permiten:** ni el filtro de ratas, ni el firewall o la protección contra bots de Vercel, ni un límite de pedidos. Verificá que esos bots reciban 200 y no 403 (es un error real y frecuente).
- **El contenido tiene que estar en el HTML que manda el servidor.** Los bots de IA no ejecutan JavaScript: lo que se dibuja solo en el navegador, para ellos no existe.
- **Sitemap** al día: solo URLs que existen, que devuelven 200 y que se quieren indexar (nada borrado, redirigido ni con `noindex`).
- **URLs** cortas, en minúsculas, con guiones y con palabras que describen la página. Si una URL cambia, redirección 301 desde la vieja. Nada de cadenas de redirecciones ni enlaces internos a 404 o 301.
- **Canonical** en cada página, apuntando a la versión `www` con `https`.
- **Enlazado interno con intención:** los artículos y guías enlazan a las páginas de servicio o producto que se quieren posicionar, con texto del enlace que describe el destino (no "click acá"). Migas de pan (breadcrumbs) en sitios con niveles.

## Paso 2: que te entiendan
- **Un solo H1 por página, que describe lo que se ofrece** (servicio + lugar), no solo el nombre de la marca. H2 y H3 ordenados, como el índice de un libro, con títulos que dicen algo (no cifras sueltas ni frases vacías), sin repetir el H1.
- **Entidad clara:** en el sitio y en los datos estructurados tiene que quedar sin dudas quién es el negocio, qué hace y dónde está. Nombre, dirección y teléfono iguales en todos lados (web, Google Business Profile, redes, directorios).
- **Datos estructurados (JSON-LD)** según el tipo de página, completos y sin campos vacíos, validados antes de publicar:
  - todo el sitio: `Organization` o `LocalBusiness` (con `sameAs` a los perfiles oficiales);
  - producto: `Product` con precio, moneda y disponibilidad reales;
  - servicio: `Service`;
  - artículo: `Article` con autor y fechas;
  - preguntas frecuentes reales: `FAQPage`;
  - sitios con niveles: `BreadcrumbList`.
- Imágenes con `alt` que describe lo que se ve, nombre de archivo descriptivo y livianas (ver `repa-web-datos`).

## Paso 3: que te valoren (y te citen)
- **Respuesta directa al principio** de cada página y de cada sección: lo importante en las primeras líneas, sin relleno. Bloques que se entienden solos, porque la IA cita fragmentos sueltos.
- **Datos concretos y reales:** precios, tiempos, garantías, modelos, cantidades. **Nunca inventados** (ver `repa-datos`); si no hay dato confirmado, no se pone.
- **Lo que solo el negocio puede aportar:** fotos de trabajos reales, casos, la experiencia del mostrador ("este modelo suele venir con…"), opinión con criterio. Es lo que la IA no puede copiar de otro lado.
- **Nada de texto genérico** ("somos una empresa líder comprometida con la calidad"). Cada frase tiene que decir algo que el cliente pueda usar.
- **Preguntas frecuentes reales** de los clientes, con respuestas cortas.
- **Autor con nombre y página de autor** en artículos y guías (experiencia, especialidad, redes). Fecha de publicación y de actualización.
- **Sin repetir palabras clave de forma forzada.** Se escribe para una persona; los sinónimos y términos relacionados ayudan.
- **Lo que pesa fuera de la web:** que otros sitios hablen del negocio (reseñas, directorios del rubro, notas, foros) pesa más para las IAs que los enlaces. Eso lo trabaja Alberto; la web lo facilita (link para dejar reseña, datos de contacto claros).
- **Negocio local:** Google Business Profile completo y al día, con fotos y reseñas respondidas. Es lo que más usan las IAs para recomendar negocios cerca.

## Títulos y descripciones (lo que se ve en Google)
- **Título:** qué hacés + dónde + por qué vos (ej.: "Cambio de pantalla Samsung en Rosario en el día | El Repa"). Único en cada página, unos 50–60 caracteres.
- **Descripción:** qué va a encontrar y por qué hacer clic, con un dato concreto. Única, unos 140–155 caracteres. Atractiva pero fiel: nunca prometer lo que la página no tiene.
- La vista previa al compartir (Open Graph y Twitter Card) se arma con la guía `repa-web-compartir`.

## Velocidad y experiencia (también es SEO)
- Core Web Vitals en verde en celular. Imágenes livianas, la imagen principal con prioridad y el resto diferidas, con el espacio reservado para que nada salte.
- Videos de YouTube en la portada: cargar una miniatura y el reproductor recién al tocarla.
- En la primera pantalla tiene que entenderse qué es, para quién y qué hacer, con la acción principal visible.

## Paso 4: que puedan interactuar
- Las acciones principales preparadas para agentes de IA: ver `repa-web-webmcp`.

## Cómo medir
- Search Console: páginas indexadas, búsquedas por las que aparece, clics y errores.
- Preguntarle a las IAs como un cliente ("estoy en Rosario y busco cambio de pantalla, ¿qué me recomendás y de dónde sacás la información?") y ver si aparece el negocio.
- Ver si el dominio figura en el índice de Common Crawl (index.commoncrawl.org): es de donde aprenden la mayoría de los modelos.
- Validador de datos estructurados de Google y PageSpeed Insights antes de dar por terminado.

## Qué hace Claude y qué aporta Alberto
- **Claude lo hace bien:** procesar y agrupar búsquedas, títulos y descripciones, estructura de páginas, datos estructurados, enlazado interno, auditoría técnica, código.
- **Con criterio de los dos:** estrategia, qué páginas crear, contenidos, SEO local, priorizar.
- **Solo Alberto:** experiencia real, fotos de trabajos, datos del negocio, reseñas, relaciones y que hablen de la marca afuera. Pedíselo en vez de inventarlo.

## llms.txt (a confirmar)
- En el curso se mostró que los archivos `llms.txt` hoy no los usan Google ni las IAs principales. Mientras Alberto no decida otra cosa, se mantiene como un extra de bajo costo, nunca como prioridad ni en lugar de todo lo anterior.
