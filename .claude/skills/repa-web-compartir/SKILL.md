---
name: repa-web-compartir
description: "Favicon, íconos (iPhone incluido) y vista previa al compartir links en WhatsApp y redes (Open Graph) en las webs de Alberto. Usar al crear una web o página nueva, o al tocar íconos, logo o imágenes para compartir."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-compartir). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Favicon y vista previa al compartir

## Favicon e íconos (siempre)
- Toda página tiene favicon, sin excepción. Si el proyecto tiene logo o imágenes propias, el ícono se hace a partir de ellas; si no, se crea uno con los colores de la marca.
- Juego completo: `favicon.ico` (o PNG de 32 px), SVG, `apple-touch-icon` de 180 px, y PNG de 192 y 512 px. En apps de un solo archivo HTML, el ícono va embebido (SVG en data URI).
- Ícono de iPhone ("agregar a inicio"): PNG opaco y truecolor en archivos fijos de `public/`, etiquetas `apple-touch-icon` escritas a mano en el `<head>`, sin manifiesto que lo pise. Se prueba en un iPhone real.
- Las URLs de íconos e imágenes que cambian llevan `?v=`.

## Vista previa al compartir (WhatsApp y redes)
- Toda web tiene que verse bien al pegar el link en WhatsApp, Instagram, Facebook, X o LinkedIn: con imagen, título y descripción.
- En cada página: `og:title`, `og:description`, `og:image`, `og:url` (con `www`), `og:type`, `og:site_name`, `og:locale` (`es_AR`) y `twitter:card` = `summary_large_image`.
- La imagen: JPG o PNG (no WebP), 1200 × 630, liviana (menos de ~300 KB para que WhatsApp la muestre), con la marca y legible en chico. URL absoluta con `https://www.`, accesible sin login y desde otros sitios (`Cross-Origin-Resource-Policy: cross-origin` solo en esa imagen).
- Las páginas importantes (producto, curso, perfil) llevan su propia imagen y texto. Si no hay, la imagen general de la marca.
- Si cambia la imagen, cambia su URL (`?v=`), porque WhatsApp y Facebook la guardan en caché.
- Se prueba con el depurador de Facebook (Sharing Debugger) y pegando el link en un WhatsApp real antes de decir "listo".
- Al volver de un pago o de una redirección, la pantalla vuelve al paso en el que estaba.
- Los links a otra página de la app que harían perder lo cargado abren en pestaña nueva. Links externos con `target="_blank" rel="noopener noreferrer"`.
