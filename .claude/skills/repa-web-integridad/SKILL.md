---
name: repa-web-integridad
description: "Chequeo de integridad antes de subir en webs de Alberto con base de datos: tests que ejecutan las consultas SQL de verdad contra un Postgres real en memoria (PGlite), tests de humo de las rutas sensibles y tests de regresión con el caso exacto de datos que falló. Evita bugs que tsc, el build y los tests de lógica pura no agarran (SQL con parámetros mal, columnas que no existen, reglas que dan mal con ciertos datos). Usar al crear o tocar consultas SQL, rutas o paneles que leen la base, o al armar la batería de tests de un proyecto."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-integridad). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Chequeo de integridad antes de subir

## El problema
`tsc`, el build y los tests de lógica pura **no ejecutan una sola consulta**. Hay dos clases de bug que se les escapan:
1. **SQL mal escrito** que solo falla al correr contra una base: un `$2` que la consulta no usa, una columna que no existe, un `join` que no trae lo esperado. El tipo no mira adentro de un string de SQL.
2. **Una regla de negocio que da mal con ciertos datos** aunque la consulta no explote (un listado que muestra un caso falso).

Caso real (NuevaAcademia, 12/2026): un panel tiraba «Error interno del servidor» por el primero y una lista de «Carritos abandonados» mostraba casos falsos por el segundo. **Ningún chequeo automático que ya existía los hubiera agarrado antes de subir.** «Debería andar» no es «listo».

## Regla
Todo proyecto web con base de datos **corre sus consultas de verdad en los tests**, contra un Postgres real y no contra un mock. Se usa **PGlite** (`@electric-sql/pglite`): Postgres real en WebAssembly, en memoria, arranca en milisegundos, sin Docker, sin internet y **sin tocar nunca la base de producción** (ver `repa-seguridad`).

## Cómo se arma
1. **Dependencia de desarrollo, nunca de producción:** `npm install -D @electric-sql/pglite`.
2. **Un enchufe en el cuello de botella de las consultas.** Buscar la función por la que pasan TODAS las consultas (en NuevaAcademia, `sql()` en `lib/db.ts`) y permitir reemplazar el cliente real por uno de prueba **sin importar PGlite en ese archivo**:
   ```ts
   let clienteDeTest: ClienteBase | null = null;
   export function _usarClienteDeTest(c: typeof clienteDeTest) { clienteDeTest = c; }
   export const sql = () => clienteDeTest ?? conexionRealDeSiempre();
   ```
3. **PGlite pesa ~27 MB.** Su `import` va **solo** en el archivo de test (al que ningún archivo de producción importa jamás). Si el archivo central de la base lo nombra, aunque sea dentro de un `if` que nunca se cumple, el bundler lo detecta y lo suma a **cada** función o página que toque la base. **Después de armarlo, hacer un build limpio (`rm -rf .next && next build`, o el que corresponda) y buscar «pglite» en la carpeta de salida: no puede aparecer ni un rastro**, ni como paquete ni en los archivos de rastreo de dependencias.
4. **Un helper de test que arma la base** (ej. `tests/db.ts`, `prepararDbPrueba()`): crea la instancia, carga el esquema (los mismos `.sql` o migraciones que crean las tablas en producción) y la conecta con `_usarClienteDeTest`. Si el proyecto «se cura solo» (cada módulo agrega las columnas y tablas que le faltan al usarse), eso anda solo contra PGlite: no se mantiene un esquema de prueba aparte a mano.
5. **Tests de humo:** llaman a las rutas y funciones más importantes (sobre todo las que arman SQL con parámetros dinámicos) con **datos inventados** y una sesión de prueba, y chequean que no exploten. Un solo archivo (ej. `tests/smoke-rutas.test.ts`) que recorre los paneles y listados.
6. **Tests de regresión puntuales:** cuando aparece un bug de este tipo, además de arreglarlo, un test con **el caso exacto de datos** que lo disparó, corriendo contra la base de prueba real. Es la regla de siempre: cada falla se vuelve un test.
7. **Todo en el mismo `npm test`**, para que corra automático y no dependa de acordarse de nada extra.

## Qué cubrir primero
No hace falta migrar todos los tests viejos. Alcanza con humo para las rutas **más sensibles**: las que ya tuvieron bugs, las que tocan **plata, permisos o datos guardados**, y los paneles y listados con filtros dinámicos. Se suman más con el tiempo. Cada pantalla o consulta nueva de ese tipo llega con su humo.

## Lo que esto NO reemplaza
- **Mirar la pantalla** (capturas, probarlo en el navegador, 320 y 1440 px) sigue haciendo falta para todo lo visual.
- **Plan y spec antes de construir** cuando el cambio toca plata o datos guardados (`repa-funcion`): esto es una red de seguridad extra, no un permiso para saltearse esos pasos.
- **La base real, en producción, no se prueba destructivamente**: los tests usan solo la base en memoria o bases locales con datos inventados.

## Errores típicos al copiarlo
1. Importar PGlite en el archivo central de la base: infla todo el sistema (se detecta mirando la salida del build).
2. Mockear las consultas en vez de ejecutarlas: no agarra nada de esta clase.
3. Datos de prueba reales o copiados de producción: siempre inventados.
4. Probar solo el camino feliz: incluir el caso con filtros vacíos, listas sin datos y el dato raro que ya falló.
5. Declarar listo sin correr `npm test` completo y el build.

## Proyectos que ya lo usan
`cursos` (PGlite en los tests, `DATA_DIR=memory`) y NuevaAcademia (`tests/db.ts`, v1.163.0). Los demás con base lo adoptan al tocar sus consultas, o cuando Alberto lo pida.
