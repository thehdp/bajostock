---
name: repa-web-panel
description: "Panel de administración y seguridad web de Alberto: ruta del panel, login con 2FA y passkeys, sesiones, CSRF, cabeceras y CSP, permisos, indexación, pagos seguros. Usar al crear o tocar el panel, el login, cabeceras o configuración de seguridad."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-panel). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Panel y seguridad web

## Panel de administración
- La ruta del panel se decide al crear cada proyecto: `/backend` o una dirección secreta larga (en una variable de entorno, guardada en KeePass). En los dos casos, `/admin` responde 404.
- Todo el contenido visible del sitio se edita desde el panel, con "Restaurar original" por campo.
- Versión, fecha del último deploy y último acceso (quién, IP y cuándo), visibles en el panel.
- Cada área nueva, su propia pestaña.
- Avisos discretos de qué variable opcional falta para una función.

## Seguridad web
- Toda web lleva toda la seguridad posible, por más simple que sea: son proyectos con información profesional y un error puede costar plata. "Es una web chiquita" no es excusa para saltear nada de esta lista.
- Cabeceras desde el primer deploy: `X-Content-Type-Options: nosniff`, `X-Frame-Options` / `frame-ancestors`, `Referrer-Policy`, `Permissions-Policy`, HSTS y CSP estricta (sin scripts ni estilos en línea; nonce cuando haga falta). `Cache-Control: no-store` en la API y en las páginas privadas. Sin `X-Powered-By`.
- Sin CDNs en tiempo de ejecución: fuentes, íconos y librerías autoalojados. Si uno es inevitable, con versión exacta y carga a demanda.
- Login del panel:
  - contraseña con scrypt;
  - 2FA con TOTP y/o passkeys;
  - sesión en cookie `HttpOnly`, `Secure`, `SameSite=Strict`, con vencimiento y cierre por inactividad;
  - CSRF (`Origin` o `Sec-Fetch-Site` + token);
  - límite de intentos guardado en la base;
  - contraseña inicial con cambio obligatorio, y cambiar la clave pide la actual;
  - mensaje de login genérico y mismo tiempo de respuesta exista o no el usuario;
  - tokens de activación guardados solo como hash;
  - llaves de acceso (passkeys) promovidas para entrar rápido;
  - auditoría de accesos y acciones (sin valores).
- Configuración inválida o débil → el sitio queda cerrado (404), nunca funciona a medias.
- Filtro de ratas en todas las webs (ver su sección).
- Indexación: por defecto toda web es indexable por Google y por las IAs (ver SEO). Nunca se indexan el panel, la API, las páginas privadas o de "gracias" ni las vistas previas: esas llevan `noindex` y quedan fuera del sitemap.
- Solo si pido que una web NO se indexe: bloqueo en 3 capas (`<meta robots>` + `X-Robots-Tag` + `robots.txt` con `Disallow: /`), verificando que siga así cada vez que se toca `vercel.json`.
- Permisos por rol y por acción, validados en el servidor en cada ruta.
- Pedidos salientes: solo https, host validado y timeout (anti-SSRF).
- Endpoints públicos con límite de pedidos y caché corta.
- Pagos: el servidor calcula el monto, el webhook se verifica con firma, el cobro es idempotente y, si no hay medio de pago configurado, falla cerrado.
