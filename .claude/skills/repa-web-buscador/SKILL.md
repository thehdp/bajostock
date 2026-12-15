---
name: repa-web-buscador
description: "Buscador inteligente para toda web de Alberto que tenga buscador (tienda, catálogo, cursos, listas): sin tildes ni mayúsculas, todas las palabras en cualquier orden, corrección de errores de tipeo contra el vocabulario real, sugerencias en vivo, etiquetas ocultas como sinónimos, historial de lo que no se encuentra. Usar al crear, tocar o revisar cualquier buscador o campo de búsqueda."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-buscador). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Buscador inteligente (obligatorio donde haya buscador)

**Todo proyecto que tenga un buscador usa esta receta.** No se arma un `like '%texto%'` suelto: la persona escribe mal, sin tildes, en otro orden, y igual tiene que encontrar. Si el proyecto no tiene buscador, no se agrega uno por esta regla.

La receta completa, con código, tablas, topes y checklist, está en `referencia.md` (misma carpeta; sale de la tienda ELCLON). Este archivo fija lo que **no se negocia**; lo demás se adapta a las tablas de cada proyecto.

## Lo que tiene que cumplir siempre
1. **Sin tildes, mayúsculas ni espacios de más.** La base guarda una columna `busqueda` calculada (`generated always as (lower(translate(...))) stored`) y el código limpia lo escrito con la misma regla. Las dos limpiezas dan igual (solo `A-Z` a minúscula) y hay un test que las compara. No usar `unaccent` (no es inmutable ni está en todos los proveedores).
2. **Todas las palabras, en cualquier orden.** Una condición por palabra, unidas con `and`; cada palabra puede estar en nombre, código, categoría, marca o etiqueta.
3. **Corrección de tipeo contra el vocabulario real del proyecto**, no contra un diccionario del idioma (así `iphone`, `samsung` o `glass` se entienden). Distancia de edición acotada: una letra cambiada, de más, de menos o dos al revés cuenta 1. Tolerancia: hasta 3 letras ninguna, 4 a 7 una, 8 o más dos.
   - Lo que ya existe (entero o como parte de una palabra) **no se toca**.
   - Se busca **lo escrito Y lo corregido**: nunca se pierde un resultado exacto.
   - Si no hay nada parecido no se inventa nada. Empate: gana la más usada, luego la alfabética.
   - El vocabulario se guarda 5 minutos en memoria; si falla su carga, se busca sin corregir.
4. **Etiquetas ocultas** para sinónimos, apodos y modelos compatibles («celu», «lcd»…): es la forma de enseñarle sinónimos, no un diccionario aparte.
5. **Orden por relevancia**: principio de palabra del nombre 4, nombre 3, marca +2, etiqueta +2, categoría +1; luego lo que tiene stock/disponible, luego lo más nuevo. Los puntos se ajustan por proyecto.
6. **Sugerencias en vivo** (si el proyecto tiene muchos ítems): desde la 2.ª letra, espera de 250 ms, cancela el pedido viejo, guarda las últimas 50 respuestas, máximo 6 sugerencias. Teclado (flechas, Enter, Esc), `combobox`/`listbox` con `aria-*`, y `preventDefault` en el toque para no perder el foco en el celular.
7. **Funciona sin JavaScript**: es un `<form method="get" role="search">` que lleva a la lista completa. Enter o la lupa muestran «Mostrando resultados para “x”. Escribiste “y”» cuando se corrigió.
8. **Volver atrás conserva la búsqueda**: el texto, los filtros y la página van en la URL (o en `sessionStorage` si es un dato personal), y al volver desde un resultado se restaura todo, scroll incluido (guía `repa-interfaz`, «Volver atrás conserva el estado»).
9. **Estados diseñados**: «Buscando…», sin resultados, y error («tocá la lupa y buscamos igual»).

## Seguridad y privacidad (no negociable)
- **SQL siempre con parámetros**; `%`, `_` y `\` escapados para que valgan por sí mismos.
- Lo escrito es **dato, nunca orden**: se limpia, se acota y se compara. Nada va pegado al SQL ni al HTML sin escapar.
- **Topes:** texto 200 caracteres (400 en la API), 8 palabras por búsqueda, 40 letras por palabra, 6 sugerencias (12 absoluto).
- El endpoint público **solo devuelve datos públicos**, con el precio ya armado por el servidor. **Nunca precios especiales, datos de la persona ni nada que dependa de la sesión**: por eso puede ir en caché compartida (`public, max-age=30, s-maxage=60, stale-while-revalidate=120`) con `X-Robots-Tag: noindex`. Los errores van con `no-store`.
- **Historial de búsquedas** (qué se busca y **qué no se encuentra**, para decidir qué cargar): no guarda quién buscó, descarta lo que parece dato personal (número largo, email, dirección web), tiene tope por minuto y se conserva ~400 días. Se anota **después** de responder.
- Si el panel o la web con login tiene su propio buscador interno (usuarios, pedidos), el mismo motor aplica, pero **el filtro de permisos y de cuenta va siempre en el servidor**.

## Limitaciones a no prometer
- No entiende significados: los sinónimos se cargan como etiquetas.
- Con cientos de miles de ítems, `like '%x%'` no alcanza: pasar a `pg_trgm` con índice GIN o a un motor de búsqueda. Con decenas de miles de palabras distintas, acotar el vocabulario por primera letra o usar un BK-tree.
- Las tildes son del castellano; para otro idioma se cambian `translate` y limpieza **juntos**.

## Pruebas obligatorias (cada falla se vuelve un test)
- Las dos limpiezas (SQL y código) dan lo mismo con tildes, mayúsculas y ñ.
- Una letra cambiada, de más, de menos o al revés se corrige; 3 letras o menos y lo escrito parcialmente (`bater`) no se tocan.
- Entre dos parecidas gana la más usada; si empatan, la alfabética.
- Con un producto exacto y otro corregido, aparecen los dos.
- `%`, `_` y `\` escritos valen por sí mismos.
- El endpoint no devuelve precios especiales ni nada de sesión.
- Teclado (flechas, Enter, Esc) y toque en celular sin cerrar antes de abrir el enlace.
- Sin JavaScript sigue llevando a la lista completa.
- Buscar, filtrar, entrar a un resultado y volver atrás: mismo texto, filtros, página y scroll.
- Con datos reales: las 20 búsquedas más comunes del negocio y errores típicos de tipeo.

## Para aplicarlo en un proyecto existente
Revisar primero cómo busca hoy. Si usa `like` simple, migrar en este orden: columna `busqueda` → `texto` y `buscador-inteligente` (se copian sin cambios) → consulta por palabras → endpoint → componente → tests. Respetar `repa-interfaz` (botones 6–8 px, 44 px en celular) y `repa-web-celular`.
