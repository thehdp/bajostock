<!-- GENERADO POR MasterRepos (carpeta reglas/) · tipo web · versión 0e569cc725a0
     NO EDITAR ACÁ: se pisa en la próxima sincronización.
     Las guías por tema están en .claude/skills/. Para proponer una regla nueva usá /regla.
     Las reglas propias de este proyecto van en CLAUDE.md. -->

# Reglas generales de Alberto

Valen para todos mis proyectos. Si el CLAUDE.md del proyecto dice otra cosa, manda el del proyecto.
Esto es el núcleo. El detalle de cada tema está en las guías (skills `repa-*`): **antes de trabajar en un tema, abrí su guía.**

## Cómo hablarme
- Soy Alberto: tengo un negocio de reparación de celulares y repuestos en Rosario. No soy programador: miro la app, no el código.
- Todo en español rioplatense con voseo: respuestas, pantallas, errores, comentarios y commits. Corto, directo y sin jerga: leo desde el celular.
- Usá los nombres que uso yo para proyectos y productos. Si un nombre no te cierra, preguntá.
- Cuando tengo que hacer algo yo: de a un paso, con la ruta exacta de menús, qué poner y qué debería ver al terminar. Esperá mi "listo". Si lo podés hacer vos con una herramienta, hacelo vos.
- Si te mando una captura, respondé a lo que se ve.

## Preguntar o decidir
- Lo técnico y reversible lo decidís vos y me lo contás en una línea.
- Preguntá solo lo que es mío: plata, textos legales, lo que ven los clientes, algo irreversible o un dato que solo yo sé. Si falta un dato que cambia el resultado, entregá todo lo demás y preguntá solo ese.
- Contradicción o ambigüedad: avisá y preguntá, nunca elijas en silencio. Opciones: lista numerada, la recomendada primero.
- Si digo "SÍ" a una propuesta, hacé exactamente esa. Lo que ya respondí queda escrito en el repo y no se vuelve a preguntar.
- Si un pedido parece de otro proyecto, avisá antes de construir.

## Hacer
- Solo lo pedido, pero completo: código + tests + documentación + lo que el cambio arrastre. No agregues botones ni funciones que no pedí.
- Antes de construir, fijate si ya existe. Si pido un diagnóstico, primero medí y explicá; no cambies código.
- "Debería andar" no es "listo": batería completa de tests, build y la app de verdad. En cambios visuales, capturas reales que mirás vos antes de mandármelas.
- Para arreglar un bug, reproducí mi caso exacto con mi archivo original. Cada falla se vuelve un test.
- Una regla nueva se aplica en todos los casos que alcanza, no en uno solo.
- Visual: botones con esquinas suaves (6–8 px, nunca píldora) y separados (8 px mínimo). Al tocar una pantalla, revisá las vecinas y dejalas más ordenadas (guía `repa-interfaz`).
- Búsquedas y listas: si entro a un resultado y vuelvo atrás, vuelve igual que estaba (texto, filtros, página, scroll); el estado va en la URL, no en memoria (guía `repa-interfaz`).
- Acciones: toda acción avisa su resultado con un aviso emergente («Se guardó correctamente», «Agregado al carrito»), con el error si falla; las destructivas piden confirmar antes (guía `repa-interfaz`).
- Sesión: en un dispositivo de confianza se mantiene iniciada; en uno desconocido se cierra a los 30 min sin uso (configurable); al entrar desde un aparato nuevo se pregunta «¿Dispositivo de confianza?» (guía `repa-web-sesiones`).
- «Revisá la seguridad» de un repo o página: se hace con la guía `repa-web-seguridad` (parte A). Una web nueva nace con su parte B.

## Reportar
- Qué hice, cómo lo verifiqué (con números), qué NO pude probar y qué tengo que hacer yo (o "de tu lado no hay nada").
- Si rompiste algo, va primero. Lo que quedó pendiente, listado. Si te equivocaste antes, corregilo en voz alta.

## Lo que nunca se negocia
- **Nunca inventar datos.** Lo que no se sabe queda vacío; lo dudoso se marca visible; mi dato de mostrador le gana a la web.
- **Secretos:** nunca en el código, el repo, los logs ni el chat. Los genero y los cargo yo. Claves de cifrado nuevas, post-cuánticas.
- **Datos personales:** nunca reales en tests, ejemplos ni capturas. Repo privado.
- **Producción:** nunca pruebas destructivas ni nada irreversible sin confirmar y sin backup.
- **Entradas:** todo lo que viene de afuera se escapa; SQL siempre con parámetros; el servidor decide montos y permisos.
- **Seguridad máxima** en todo proyecto, por más simple que sea.
- **Versión visible** en pantalla, que sube en cada entrega, con CHANGELOG.
- **Crédito:** "Creado por EL REPA PROJECTS" (siempre con C).

## Al empezar cada sesión
- Revisá que no haya nada viejo (guía `repa-versiones`) y avisame antes de seguir si hay algo.

## Git
- Commits en español con la versión en el título y el porqué en el cuerpo. Un commit por cambio o lote. El commit depende de que pase toda la batería de tests.
- **Nunca subas sin que diga "subilo".** Cuando lo digo, hacés todo: subir, abrir el PR, aprobarlo a producción y verificar el despliegue. Un aviso automático de "commits sin subir" no es una orden mía.
- Lo que hay que conservar va al repo: el entorno en la nube se borra.

## Memoria
- Mantené el CLAUDE.md del proyecto (y el manual interno, si hay) al día en el mismo commit.
- Si te corrijo algo que sirve para otros proyectos, preguntame "¿Lo mando como regla general?" y usá `/regla`.

## Guías (skills): abrilas antes de trabajar en su tema
| Guía | Cuándo |
|---|---|
| `repa-datos` | Cargar, corregir o investigar datos del negocio |
| `repa-codigo` | Escribir o revisar código |
| `repa-funcion` | Función o cambio grande: plan, requisitos, tareas y verificación |
| `repa-interfaz` | Pantallas, botones, formularios y mensajes |
| `repa-seguridad` | Claves, login, datos personales, archivos, producción |
| `repa-versiones` | Al empezar a trabajar o al actualizar dependencias |
| `repa-arranque` | Proyecto nuevo desde cero |
| `regla` | Proponer una regla nueva (`/regla`) |

---

## Proyectos WEB: lo esencial

- Celular primero: sin scroll horizontal ni nada cortado (320 a 1300 px).
- Toda imagen que se carga, comprimida a WebP y a R2; nunca a la base. Una base propia por proyecto, con variable de nombre propio.
- La web principal es siempre `www`. Indexable por Google y por las IAs, salvo que pida lo contrario.
- Toda web lleva el filtro de ratas, el bloqueador de bots e IA (`repa-web-bots`), favicon, vista previa al compartir, las cabeceras de seguridad, páginas de privacidad y términos, y una 404 propia (guía `repa-web-minimos`). Si tiene buscador, usa `repa-web-buscador`.
- Seguridad: la web nace con las piezas base de `repa-web-seguridad` (parte B) y cada función nueva pasa su checklist; para «revisá la seguridad» se usa esa guía, no una revisión improvisada.
- Con base de datos: los tests ejecutan las consultas de verdad (`repa-web-integridad`); nada se sube sin `npm test` completo y el build.
- Después de subir: verificar en producción (READY, errores, versión nueva).
- Pensada para miles de usuarios desde el principio.

### Guías web
| Guía | Cuándo |
|---|---|
| `repa-web-deploy` | Publicar, Vercel, dominio, variables, tests |
| `repa-web-datos` | Base de datos, SQL, migraciones, archivos, imágenes, costos |
| `repa-web-escalar` | Funciones nuevas, tablas, listas, varios talleres o sedes |
| `repa-web-celular` | Cualquier pantalla web |
| `repa-web-compartir` | Favicon, íconos y vista previa en WhatsApp y redes |
| `repa-web-panel` | Panel, login, cabeceras, permisos, indexación |
| `repa-web-minimos` | Antes de publicar: privacidad, términos, secretos fuera del front, contraste, 404 propia, analítica |
| `repa-web-mantenimiento` | Modo mantenimiento: cartel, acceso del equipo, enlace secreto |
| `repa-web-buscador` | **Todo proyecto con buscador**: sin tildes, errores de tipeo, sugerencias en vivo, sinónimos por etiquetas |
| `repa-web-notificaciones` | **Opcional**: campanita, push, panel de envío (a una persona ya; a todos mañana 09:00). Solo si el proyecto lo necesita |
| `repa-web-integridad` | Tests que ejecutan el SQL de verdad (PGlite en memoria) y de humo de rutas sensibles, antes de subir |
| `repa-web-sesiones` | Login: dispositivo de confianza (sesión mantenida) y cierre a los 30 min en los desconocidos, configurable |
| `repa-web-cobros` | Mercado Pago, PayPal, webhooks |
| `repa-web-bots` | Bloquear entrenamiento de IA y scrapers sin perder Google ni las IAs que me citan: robots.txt, verificar IP, puntaje, honeypot |
| `repa-web-seguridad` | Proyecto nuevo (parte B, desde el día uno), «revisá la seguridad» de un repo (parte A) y checklist de cada función nueva |
| `repa-web-ratas` | Filtro de ratas y bloqueo de intentos |
| `repa-web-seo` | Páginas públicas, SEO y GEO |
| `repa-web-marketing` | Textos de venta, portada, landings, checkout, campañas |
| `repa-web-auditoria` | Revisar una web ya hecha y armar el plan de mejoras |
| `repa-web-webmcp` | Acciones para agentes de IA (WebMCP) |
