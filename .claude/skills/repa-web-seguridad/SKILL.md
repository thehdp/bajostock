---
name: repa-web-seguridad
description: "Seguridad de las webs de Alberto con login, base de datos y archivos, sacada de la auditoría completa de Repa Center: Parte B para que un sistema nuevo nazca sin agujeros (piezas base, sesión, aislamiento entre clientes, entradas, SQL, links públicos, archivos, cabeceras, auditoría, checklist por función) y Parte A para auditar uno existente con cuatro revisiones en paralelo. Usar cuando Alberto pide revisar, auditar o mejorar la seguridad de un repo o página, al crear un proyecto web nuevo, y en cada función nueva que toque sesión, permisos, datos de clientes, links públicos, archivos o exportaciones."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-seguridad). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Seguridad web: nacer sin agujeros y auditar lo que ya existe

La guía completa está en **`AUDITORIA-SEGURIDAD.md`** (misma carpeta): Parte A para auditar, Parte B para crear. Sale de la auditoría de Repa Center (V1.14.0); cada punto marcado ★ fue un agujero real. Los nombres de funciones (`requireUser`, `assertOwn`, `sid`, `tooMany`…) son los de Repa Center: en otro sistema pueden llamarse distinto, lo que importa es que **exista una función que haga eso y que se use en todos lados**.

Complemento: **`APLICADO-ELCLON.md`** (misma carpeta) = lo que se agregó y verificó en ELCLON (auditorías 18 y 19/12/2026): base solo en producción, topes por red y por día de toda la tienda, alertas de seguridad al administrador, limpieza diaria de tablas que crecen solas, una línea de registro por cron, llamadas salientes con lista blanca, medir antes de afirmar. **Su sección 5 (checklist de 15 puntos) se pasa también en proyecto nuevo y al auditar**, junto con B.12. Los nombres de archivos son de ELCLON.

## Cuándo se usa cada parte
1. **Proyecto web nuevo** → **Parte B desde el día uno.** Las piezas base (B.1) se arman **antes de la primera pantalla**, y el `CLAUDE.md` del proyecto lleva la línea: *«Seguridad: cumplir siempre la guía `repa-web-seguridad`, parte B. Toda función nueva pasa el checklist B.12 antes de mostrarse.»*
2. **Alberto pide «revisá la seguridad» de un repo o una página** (en cualquier palabra: auditoría, agujeros, ¿es seguro?, revisá la sección de seguridad) → **Parte A completa.** Se hace con esta guía, no con una revisión improvisada.
3. **Cada función nueva** de un sistema con login, datos de clientes, links públicos, archivos o exportaciones → **checklist B.12** antes de mostrarla.

## Cómo se hace una auditoría (Parte A)
- **Primero leer, después tocar:** inventario completo antes de corregir.
- **Cuatro revisiones de solo lectura en paralelo** (subagentes si el repo es grande): rutas API y páginas; acciones del servidor; sesión, tokens y cabeceras; SQL y aislamiento. Cada una devuelve archivo:línea, qué pasa, **quién lo puede aprovechar y qué consigue**, gravedad y arreglo. **Un hallazgo que no se explica con un caso concreto no es un hallazgo.**
- A mano: `npm audit --omit=dev`, secretos en el historial de git, archivos que no deberían estar, cabeceras con `curl -I`.
- **Cada arreglo lleva su prueba** (lógica pura, SQL con base real —ver `repa-web-integridad`— y el flujo en el navegador con tres usuarios: dueño, admin y uno sin permisos). Se repite el ataque para ver que ahora falla.
- **Datos reales de producción: solo lectura** (contar filas raras). Nunca se corrigen sin avisar. **Nunca se escribe una contraseña, token o clave** en el repo, el informe ni el chat.
- **Lo que no se cambia se anota con el motivo.** Nada queda «para después» sin decisión.
- **Informe final en español claro y sin jerga:** qué se encontró (de más grave a menos), qué se corrigió, qué cambia para los usuarios, qué se probó y **qué no se pudo probar en vivo**, qué se decidió no cambiar y por qué, y qué hay que migrar en la base.
- Se entrega y sube según las reglas del proyecto (en general, **solo con «subilo»**).

## Qué aplica según el tipo de proyecto
- **Web con login, base y archivos** (cursos, ELCLON, NuevaAcademia, PSCHECK, KBenLinea, RepaCenter): toda la guía.
- **Web con base pero sin cuentas de usuario**: secciones de entradas, SQL, rutas públicas, cabeceras, archivos y repositorio.
- **Apps de un solo HTML** (pin-match, glass-match…): solo lo que cabe: secretos, cabeceras, escape de lo que se muestra, `localStorage`, recursos externos con versión fija. El resto se marca «no aplica», no se inventa.
- **Servidor de licencias / APIs**: autenticación por token, límites por token, comparaciones en tiempo constante, nada de datos en la URL.

## Lo que no se negocia (resumen de B.13 y B.12)
- Toda página y acción pide **sesión, rol y permiso en el servidor**; ocultar el botón no cuenta.
- **Todo id que llega del navegador pasa por `assertOwn`** y los hijos se validan por su padre real, nunca por un campo oculto. Toda tabla de negocio con `shop_id`/cliente y **prueba con dos clientes** desde el primer día.
- **SQL siempre con parámetros**; `like` con escape; `limit` en toda lista; lo de un solo uso en una sola sentencia o con candado.
- **Todo texto con tope de largo, todo número con rango, toda fecha validada**; redirecciones solo a rutas internas.
- **Tokens con propósito y vencimiento**; en la base solo el hash; comparar con `timingSafeEqual`; **un link secreto nunca va en la dirección** (se muestra una vez con `flash`).
- **Lo que deja un acceso duradero** (confiar en un aparato, registrar una llave, vincular Google, cambiar contraseña o 2FA) **pide haber ingresado hace poco**, deja `audit()` y avisa a la persona.
- Baja o restablecimiento de una cuenta → **`revokeAccess()`**: sesiones, dispositivos, llaves y push. Nadie modifica a alguien de más rango.
- **Imágenes siempre por `storeImage()`** (re-codificadas, con tope), privadas por defecto, nunca en la base.
- **La IP sale de un solo lugar**; rutas públicas con límite; el servidor solo llama a hosts de lista blanca.
- **CSV con `csvCell`** (inyección de fórmulas); cabeceras completas; `noindex` en lo privado y en páginas con token.
- Nunca mostrar `error.message` al usuario; nunca contraseñas ni tokens en logs ni respuestas; nunca «deshacer» algo firmado (se anula y se crea uno nuevo).

## Cómo conviven con otras reglas
- **`repa-seguridad`** es el núcleo general (secretos, datos personales, producción); esta guía es el detalle técnico de las webs.
- **`repa-web-sesiones`** (dispositivos de confianza): coinciden; para lo que deja un acceso duradero se exige ingreso de los **últimos 15 minutos** (ver ahí).
- **`repa-web-panel`**, **`repa-web-bots`**, **`repa-web-ratas`**: la guía de seguridad los cita (puntos 14 y 3); no los reemplaza.
- **`repa-web-integridad`** da el motor de pruebas (PGlite, dos clientes) que pide B.11.

## Decisiones que se vuelven a tomar en cada sistema (A.4)
Para un sistema **nuevo**, las excepciones de la auditoría original **no se heredan**: tokens de links públicos guardados con **hash** si se muestran una sola vez; secreto de sesión de **32 caracteres como mínimo** (la app no arranca si falta o es corto); **tabla de sesiones** para poder cerrar cualquiera; validar `iss`, `aud`, `exp` y `nonce` del `id_token` de Google aunque llegue por TLS. En un sistema existente, lo que no se cambia se anota con su motivo.

## Qué NO reemplaza
Mirar la pantalla y probar en vivo; el plan y la spec cuando se toca plata o datos guardados (`repa-funcion`); la revisión humana de textos legales. Siempre se anota **qué no se pudo probar en vivo**.
