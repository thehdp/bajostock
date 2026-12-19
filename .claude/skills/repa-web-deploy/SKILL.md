---
name: repa-web-deploy
description: "Deploy de webs de Alberto en Vercel: conexión al repo, Node, verificación después de subir, variables de entorno, dominio www, vistas previas y tests con Playwright. Usar al publicar, configurar Vercel, el dominio o las variables."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-deploy). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Deploy y verificación

## Deploy (Vercel)
- Proyecto conectado al repo desde el día uno. `buildCommand` y `outputDirectory` explícitos. La versión de Node fijada igual en `engines` y en el proyecto de Vercel.
- Si el proyecto tiene panel, el panel muestra una tarjeta "Versiones" con avisos cuando algo está viejo o por vencer: la versión de Node con la que corre y las dependencias clave (Next.js, tesseract.js, etc.) con la fecha de la última revisión. Las fechas de vencimiento se consultan con caché de un día y timeout; si no se pueden consultar, se usa una tabla guardada en el código, y la tarjeta nunca rompe el panel.
- Después de subir: esperá a que el despliegue esté en READY, revisá los errores de ejecución y verificá en producción (código HTTP, contenido nuevo, `/version.json` o equivalente con la versión nueva). Un deploy creado no es un deploy funcionando.
- Distinguí "cambio de datos" de "cambio de código que necesita deploy".
- Una variable nueva o cambiada no se aplica hasta el Redeploy.
- Cambios de infraestructura, en este orden: código compatible con las dos configuraciones → deploy → cambiar la variable → redeploy → verificar.
- No despliegues si faltan variables críticas. Si faltan en producción, que se vea una página de error que diga cuál falta, no "error interno".
- Las URLs de vista previa quedan detrás de la protección de Vercel. `*.vercel.app` redirige al dominio canónico. Las variables de la base, solo en Production.
- La web principal siempre es `www.<dominio>`: el dominio sin `www` redirige con 308 a `www`, y canonical, sitemap, links y Open Graph salen con `www`. Después de cambiar el dominio principal, redeploy. Los DNS los cargo yo, con pasos.
- Si Vercel rechaza el build por una vulnerabilidad, se actualiza la dependencia; no se saltea el chequeo.
- Si pido que una web no se indexe: nombre de proyecto en Vercel difícil de adivinar y sin links desde sitios públicos.

## Tests web
- Playwright contra la app real, con servicios externos simulados (pagos, cotización, R2). Cero errores de consola. Capturas de compu y celular.
- Si hay público: accesibilidad con axe-core.
