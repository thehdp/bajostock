---
name: repa-arranque
description: "Checklist de Alberto para arrancar un proyecto nuevo (web o programa de Windows): qué preguntar, archivos iniciales, primera entrega y registro en MasterRepos. Usar cuando se crea un proyecto desde cero."
---
<!-- GENERADO POR MasterRepos (reglas/skills/general/repa-arranque). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Arranque

Las reglas y las barreras de validación se escriben ANTES de la primera función: son las que hacen seguro todo lo demás.

## 1. Antes de escribir código, confirmar conmigo
- ¿Es web o programa de Windows? ¿Hay algo que NO deba indexarse (por defecto todo se indexa)? ¿Quién lo usa y desde qué (celular o PC)? ¿Guarda datos personales? ¿Cobra plata? Si es web con panel: va con dirección rotativa automática (guía `repa-web-panel`), salvo licencias, que es aparte.
- Juntá los insumos reales: ejemplos de cada forma en que llegan los archivos o capturas, el catálogo y un ejemplo del resultado esperado. Describí lo que ves antes de programar.

## 2. Archivos iniciales
- `CLAUDE.md` del proyecto: qué es, stack, reglas de negocio no negociables (y qué NO cuenta como evidencia), esquema de datos, pipeline numerado, estado actual. Importa estas reglas generales.
- `.gitignore` amplio por patrón, repo privado, `README.md`, `CHANGELOG.md` con "V1.0 · fecha", `docs/decisiones.md` y `.env.example` (solo nombres, comentados).
- Datos de ejemplo inventados con los casos borde.
- Validador y tests antes de cargar datos. Las tolerancias y los valores cerrados se definen antes.

## 3. Web
- Proyecto en Vercel conectado al repo, base propia con variable propia, R2 si hay archivos.
- **Seguridad desde el día uno** (guía `repa-web-seguridad`, parte B): piezas base (`db`, `auth`, `tenant`, `form`, `constants`, `client-ip`, límites, `audit`, `storage`, `csv`, `flash`) armadas **antes de la primera pantalla**, secreto de sesión de 32 caracteres o más, tabla de sesiones y prueba con dos clientes; la línea de seguridad en el `CLAUDE.md` del proyecto.
- Cabeceras de seguridad e indexación decididas en el primer deploy.
- **Bloqueador de bots e IA** desde el primer deploy (guía `repa-web-bots`): `robots.txt` con entrenamiento bloqueado y búsqueda permitida, verificación de IP, puntaje y honeypot; si es un sistema cerrado, `Disallow: /` y `noindex`.
- Si hay panel: login completo con 2FA antes de la primera pantalla.
- `/version.json` con versión, commit y fecha.
- Favicon, juego de íconos e imagen para compartir desde el primer deploy.
- Primer deploy con la app vacía, verificado en producción (cabeceras incluidas).

## 4. Programa de Windows
- Carpeta de código y carpeta de salida, archivo de origen del código de terceros y de licencias.
- `version.txt` como única fuente de la versión.
- Si habla con un servidor: contrato escrito y seguridad (firma, DPAPI, huella) desde el inicio, no al final.
- Compilación protegida probada temprano con el exe real.

## 5. Primera entrega
- Un prototipo mínimo que muestre lo central (ej.: la tabla con lo leído) antes del entregable completo.
- Recorrido completo (build, tests, deploy o compilación) con la versión visible.
- Después, las funciones de a una, en lotes chicos.

## 6. Registrarlo
- Agregá el proyecto a `projects.json` de MasterRepos: backups, salud y reglas generales.
