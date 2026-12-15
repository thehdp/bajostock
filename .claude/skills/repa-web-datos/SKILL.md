---
name: repa-web-datos
description: "Base de datos y archivos en las webs de Alberto: base propia por proyecto, Neon, migraciones, SQL, transacciones, R2, imágenes a WebP, retención y costos de Vercel y Neon. Usar al crear tablas, consultas, subir archivos o imágenes."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-datos). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Base de datos, archivos y costos

## Base de datos y archivos
- Una base propia por proyecto, con variable de nombre propio (`<PROYECTO>_DATABASE_URL`). Nunca `DATABASE_URL` genérica ni respaldo a ella (con un test que lo verifica). Conexión por el pooler.
- En Vercel el disco es efímero: nada de SQLite ni de archivos en disco. Postgres (Neon) para datos y Cloudflare R2 para archivos.
- Migraciones idempotentes que corren solas (`IF NOT EXISTS` + una huella para no repetir el DDL en cada arranque). Se corren dos veces en las pruebas: la segunda no debe hacer nada. Un cambio de esquema se prueba en una rama descartable de Neon antes de producción.
- SQL: con `join`, columnas siempre calificadas (`o.estado`). Cada consulta nueva se prueba abriendo la pantalla contra una base local con datos, no solo con el chequeo de tipos. Índice en lo que se filtra u ordena (trigram para `like '%…%'`), `limit` y paginación en toda lista.
- Movimientos que tocan varias filas (stock, plata): transacción con `select … for update` y validación (el stock nunca queda negativo).
- Conexiones solo desde el módulo de base, con un pool chico.
- Operaciones de varios pasos, en una transacción.
- Lo guardado en la base gana sobre el valor por defecto del código: si cambia un default, hace falta una migración de datos de una sola vez.
- Archivos pesados en R2 privado, con claves por taller; en la base, solo la referencia y su SHA-256. Las fotos privadas se sirven solo con sesión y chequeo de dueño. Si R2 falla, la operación no se pierde. Caché inmutable con nombre único por versión.
- Toda imagen que se carga (desde la web o el panel) se comprime a WebP (máx. ~1600 px, calidad ~80) y se sube a R2. Nunca a la base de datos ni al repo: en la base queda solo la clave. Única excepción: íconos y vista previa al compartir, que piden PNG o JPG.
- Pantalla de diagnóstico: a qué base está conectado, peso por tabla y último error, sin mostrar nunca la cadena de conexión.
- Supabase: RLS activado en todas las tablas.
- Retención de datos definida y escrita. Borrado con confirmación y exportación previa.
- Cada sistema con su propia variable y su propia base; un backup va a una base aparte.
- Las tablas que crecen solas (intentos, logs, tokens vencidos) se limpian solas. El backup cubre toda carpeta de archivos nueva.

## Costos (Vercel y Neon cobran por uso)
- Funciones en la misma región que la base; `maxDuration` explícito en rutas pesadas.
- Nada de `force-dynamic` si la página puede ser estática o cacheada.
- Después de cambiar datos, se invalida solo lo que corresponde (por etiqueta o ruta), nunca todo el sitio.
- Sin consultas de más en el layout; lo que se pueda, en una sola consulta.
- Endpoints públicos con caché corta. Cron nuevo: barato, idempotente y protegido con un secreto.
