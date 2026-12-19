---
name: repa-web-minimos
description: "Mínimos que lleva toda web de Alberto antes de publicarse: página de privacidad, términos y condiciones, secretos fuera del código del navegador, contraste de color (WCAG AA), página 404 propia y analítica de visitas sin cookies. Usar al crear una web, al revisar si está lista para publicar, o al tocar el pie de página, el 404, los colores, las variables de entorno públicas o la medición de visitas."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-minimos). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Mínimos de toda web

Lista de control para antes de publicar. Cada punto se verifica de verdad (no "debería andar") y se anota en el CHANGELOG cuando se agrega o se cambia.

Vale para toda web que ve el público o que guarda datos de personas. Una herramienta interna de mostrador sin cuentas, sin formularios y sin datos de personas queda afuera de los puntos 1, 2 y 6 (los otros sí le valen). Quedan afuera de toda esta guía serverlicencias y MasterRepos.

## 1. Página de privacidad
- Toda web lleva una página de **Política de privacidad**, enlazada desde el pie de **todas** las páginas y desde cada formulario y checkout.
- Dice lo que el sitio hace de verdad: qué datos recoge, para qué, cuánto tiempo los guarda, con qué servicios los comparte (hosting, base de datos, pagos, analítica) y cómo pedir verlos o borrarlos. Si el código cambia lo que recoge, el texto se actualiza en el mismo commit.
- Pensada para Argentina (Ley 25.326 de protección de datos personales). Declara también lo que se guarda en el navegador (cookies y localStorage, por ejemplo el identificador del filtro de ratas).
- **El texto lo propongo yo como BORRADOR** y lo marco para que lo revise un abogado. Nunca lo doy por definitivo y no lo cambio sin tu OK (ver `repa-seguridad`).
- El texto vive en un solo lugar del código, con la fecha de última modificación visible en la página.

## 2. Términos y condiciones
- Misma regla que la privacidad: página propia, enlazada en el pie de todas las páginas, y en el checkout o en el formulario de registro con una casilla de aceptación **que nunca viene tildada**.
- Cubre lo que corresponde a esa web: qué se ofrece, precios y pagos, entregas, garantías y devoluciones, cuentas de usuario y responsabilidades.
- Borrador mío, revisión de abogado, y tu OK antes de publicar. Fecha de última modificación visible.

## 3. Secretos fuera del código del navegador
- Ninguna clave, token, cadena de conexión ni secreto llega al navegador: ni en el HTML, ni en el JavaScript, ni en variables "públicas" (`NEXT_PUBLIC_*`, `VITE_*` y equivalentes), ni en sourcemaps de producción, ni en el repo.
- Lo que necesita un secreto lo hace el **servidor**; el navegador solo recibe el resultado. Una variable pública solo puede tener un valor que daría igual mostrar en una vidriera (por ejemplo la dirección pública del sitio).
- Antes de publicar: buscar en la carpeta de salida del build (`.next/static`, `dist` o similar) los valores de cada variable secreta y patrones de claves (`sk_`, `Bearer`, `postgres://`, `AGE-SECRET-KEY`). Si aparece uno, no se publica.
- Después de publicar: abrir el sitio en producción y mirar "Ver código fuente" y la pestaña de red. Un secreto que aparece ahí se considera filtrado y se rota (ver `repa-seguridad`).
- Sourcemaps de producción desactivados o privados.

## 4. Contraste de color (WCAG AA)
- Texto normal: contraste de al menos **4,5 a 1** contra su fondo. Texto grande (desde 24 px, o 19 px en negrita) y bordes de botones y campos: al menos **3 a 1**.
- Se mide, no se mira a ojo: Lighthouse (Accesibilidad) o axe sobre cada pantalla principal, en modo claro **y** oscuro si el sitio tiene los dos. Textos de al menos 11 px.
- Nada se distingue solo por el color: un semáforo o un estado lleva también texto o ícono.
- Los textos de ayuda, los placeholders y los botones deshabilitados también cuentan.

## 5. Página 404 propia
- Toda dirección que no existe muestra **una página 404 con el diseño del sitio**, con el código HTTP real **404**.
- **No se redirige al inicio**: Google lo trata como un error "soft 404", ensucia el posicionamiento, y a la persona le esconde que se equivocó de dirección.
- La página dice en español claro "No encontramos esta página", ofrece un botón **"Volver al inicio"** y los enlaces a las secciones principales. Lleva `noindex` y no aparece en el sitemap.
- Una dirección que sí existió y cambió se redirige con 301 a la nueva (ver `repa-web-seo`), no con 404.
- **El panel oculto y las rutas que no deben existir** (`/admin`, `/p/xxx`, ids ajenos) devuelven **esta misma página 404**, idéntica a la de cualquier dirección inexistente. Si fuera distinta, delataría que ahí hay algo.

## 6. Analítica de visitas
- Toda web pública mide visitas: páginas vistas, de dónde llegan, qué páginas se usan más y cuántos avanzan (clic en WhatsApp, envío de formulario, inicio de compra).
- Por defecto **Vercel Web Analytics**: no usa cookies, no guarda datos personales, su script sale del mismo dominio del sitio (cumple "sin CDNs en tiempo de ejecución") y no obliga a poner aviso de cookies.
- **Google Analytics y herramientas parecidas no se usan sin mi OK**, porque usan cookies y obligan a un aviso que decidí no poner.
- Los eventos de conversión llevan solo el nombre de la acción: nunca un nombre, un email, un teléfono ni un monto de un cliente.
- No se mide el panel ni las páginas privadas.
- La política de privacidad declara qué se mide (ver el punto 1).
- Después de publicar: entrar al sitio, hacer una acción de conversión y confirmar que aparece en el panel de analítica.
