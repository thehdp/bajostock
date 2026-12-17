# El buscador de la tienda: cómo funciona y cómo llevarlo a otro proyecto

Este documento explica el buscador de ELCLON (la tienda de EL REPA) para poder copiarlo a otro proyecto. Está escrito para quien lo va a implementar: dice **qué hace**, **cómo está armado**, **por qué se decidió así** y **qué hay que adaptar**. Los nombres de archivo son los de este repo (`src/…`).

## 1. Qué hace, en una pantalla

| La persona escribe… | Qué pasa |
|---|---|
| `bateria` | Aparecen sugerencias con foto, nombre, precio y si hay stock **mientras escribe** (desde la 2.ª letra). |
| `Batería`, `BATERIA`, `bateria ` | Da lo mismo: no importan tildes, mayúsculas ni espacios de más. |
| `samsung bateria` o `bateria samsung` | Trae lo que cumple **todas** las palabras, en **cualquier orden**. |
| `samsumg` (dos letras mezcladas) | Lo corrige a `samsung` y busca igual. |
| `bateia` (una letra de menos) / `baterriaa` (de más) / `baterya` (cambiada) | Lo corrige a `bateria`. |
| `cargadores` cuando solo existe `cargador` | Lo encuentra (el plural sale de la corrección, ver 4.4). |
| `7790001112223` (código de barras) o el código interno | Encuentra el producto. |
| Una palabra que está en una **etiqueta oculta** (por ejemplo «lcd» para pantallas) | Encuentra el producto aunque no esté en el nombre. |
| Enter o la lupa | Va a la lista completa de resultados y muestra «Mostrando resultados para “samsung”. Escribiste “samsumg”». |
| Sin JavaScript | Sigue siendo un formulario común (`GET`) que lleva a la lista completa. |

La idea central: **se corrige contra el vocabulario real de la tienda**, no contra un diccionario del idioma. Así `iphone`, `samsung` o `glass` se entienden aunque no existan en ningún diccionario, y nunca se «corrige» a una palabra que la tienda no vende.

## 2. Las piezas

```
 ┌────────── navegador ──────────┐        ┌──────────────── servidor ────────────────┐
 │ BuscadorEnVivo.tsx            │  GET   │ /api/buscar/route.ts                      │
 │  · espera 250 ms, mín. 2 letras│ ─────▶ │  · valida largo, resuelve la sucursal     │
 │  · cancela pedidos viejos     │        │  · armarSugerencias (sugerencias.ts)      │
 │  · guarda 50 respuestas       │ ◀───── │     └ sugerirProductos (consultas.ts)     │
 │  · flechas / Enter / Esc      │  JSON  │          └ alternativasDeBusqueda          │
 └───────────────────────────────┘        │               (buscador-inteligente.ts)   │
                                          │               └ vocabulario (caché 5 min) │
                                          └───────────────────────────────────────────┘
```

| Archivo | Qué hace |
|---|---|
| `src/lib/tienda/texto.ts` | Limpia el texto (sin tildes, minúsculas) y lo parte en palabras, con topes. |
| `src/lib/db/migraciones/0003_busqueda.ts` | Columna calculada `busqueda` (el texto ya limpio) en la base. |
| `src/lib/tienda/buscador-inteligente.ts` | La corrección: distancia de edición, tolerancia, vocabulario y caché. **No depende del proyecto**: se copia tal cual. |
| `src/lib/tienda/consultas.ts` | `dondeEsta`, `condicionesDePalabras`, `puntajeDePalabras`, `buscarProductos` (lista completa) y `sugerirProductos` (el buscador en vivo). |
| `src/lib/tienda/sugerencias.ts` | Convierte los productos en lo que ve el navegador (precio ya calculado por el servidor, enlace, foto). |
| `src/app/api/buscar/route.ts` | El endpoint público. |
| `src/componentes/BuscadorEnVivo.tsx` | El campo con la lista desplegable. |
| `src/lib/tienda/busquedas.ts` | Historial de lo que se busca (y de lo que no se encuentra). |
| `tests/unitarios/buscador-inteligente.spec.ts` | Las pruebas de la corrección. |

## 3. Sin tildes ni mayúsculas: dos limpiezas que tienen que dar lo mismo

La búsqueda compara **texto limpio contra texto limpio**:

* En la base, cada tabla buscable tiene una columna `busqueda` **calculada y guardada** (`generated always as (...) stored`) con el nombre (y el código) pasados por `lower(translate(...))`.
* En el código, `limpiarTexto()` hace la misma limpieza con lo que escribió la persona.

```sql
alter table productos add column busqueda text generated always as (
  lower(translate(
    nombre || ' ' || coalesce(sku, ''),
    'áàâäãéèêëíìîïóòôöõúùûüñçÁÀÂÄÃÉÈÊËÍÌÎÏÓÒÔÖÕÚÙÛÜÑÇ',
    'aaaaaeeeeiiiiooooouuuuncaaaaaeeeeiiiiooooouuuunc'
  ))
) stored;
```

```ts
const CON_TILDE = "áàâäãéèêëíìîïóòôöõúùûüñçÁÀÂÄÃÉÈÊËÍÌÎÏÓÒÔÖÕÚÙÛÜÑÇ";
const SIN_TILDE = "aaaaaeeeeiiiiooooouuuuncaaaaaeeeeiiiiooooouuuunc";

export function limpiarTexto(texto: string): string {
  let resultado = "";
  for (const letra of texto) {
    const posicion = CON_TILDE.indexOf(letra);
    resultado += posicion === -1 ? letra : (SIN_TILDE[posicion] ?? letra);
  }
  // Solo las letras ASCII: igual que lower() de la base, que no depende del idioma del servidor.
  return resultado.replace(/[A-Z]/g, (l) => l.toLowerCase());
}
```

Decisiones y por qué:

* **`translate` y no la extensión `unaccent`**: `unaccent` no es «inmutable» (Postgres no deja usarla en una columna calculada) y puede no estar disponible en el proveedor (Neon, Supabase…). `translate` sí.
* **Solo `A-Z` en minúsculas, no `toLowerCase()` general**: el `lower()` de Postgres depende de la configuración regional del servidor; el de JavaScript, del motor. Limitándolo a ASCII, ambos dan **exactamente** lo mismo.
* **Hay que tener una prueba que compare las dos limpiezas** (hay una en este repo). Si alguien cambia una y no la otra, la búsqueda empieza a fallar sin avisar.
* Todas las tablas que se buscan (productos, categorías, marcas, etiquetas) llevan su propia columna `busqueda`.

## 4. La corrección de lo escrito (el «inteligente»)

Todo está en `buscador-inteligente.ts`. Son funciones puras (sin base ni framework) salvo la carga del vocabulario.

### 4.1 Distancia de edición (Damerau–Levenshtein acotada)

Cuenta cuántos cambios de una letra hacen falta para pasar de una palabra a otra. Cada uno de estos casos cuenta **1**:

* una letra **cambiada** (`baterya` → `bateria`),
* una letra **de más** (`bateriaa`),
* una letra **de menos** (`bateia`),
* **dos letras juntas al revés** (`baterai`, `smasung`).

Es «acotada»: si ya se pasó del tope, corta y devuelve `tope + 1` sin terminar la tabla. Eso la hace barata aunque se compare contra miles de palabras. Además, si los largos difieren más que el tope, ni se calcula.

```ts
export function distanciaEdicion(a: string, b: string, tope: number): number {
  if (Math.abs(a.length - b.length) > tope) return tope + 1;
  const filas: number[][] = [];
  for (let i = 0; i <= a.length; i += 1) filas.push(new Array<number>(b.length + 1).fill(0));
  for (let i = 0; i <= a.length; i += 1) filas[i]![0] = i;
  for (let j = 0; j <= b.length; j += 1) filas[0]![j] = j;
  for (let i = 1; i <= a.length; i += 1) {
    let minimo = Number.POSITIVE_INFINITY;
    for (let j = 1; j <= b.length; j += 1) {
      const costo = a[i - 1] === b[j - 1] ? 0 : 1;
      let d = Math.min(filas[i - 1]![j]! + 1, filas[i]![j - 1]! + 1, filas[i - 1]![j - 1]! + costo);
      // dos letras juntas al revés cuentan como un solo cambio
      if (i > 1 && j > 1 && a[i - 1] === b[j - 2] && a[i - 2] === b[j - 1]) d = Math.min(d, filas[i - 2]![j - 2]! + 1);
      filas[i]![j] = d;
      if (d < minimo) minimo = d;
    }
    if (minimo > tope) return tope + 1; // ya no puede mejorar: se corta
  }
  return filas[a.length]![b.length]!;
}
```

### 4.2 Cuánto error se tolera según el largo

```ts
export function toleranciaDe(largo: number): number {
  if (largo <= 3) return 0;      // «sam», «lcd»: no se corrigen (se confundirían con otras)
  return largo <= 7 ? 1 : 2;     // 4 a 7 letras: 1 error; 8 o más: hasta 2
}
```

Es la decisión que más evita errores raros: una palabra de 3 letras con «1 error» podría ser casi cualquier otra. Las cortas se buscan **tal cual**.

### 4.3 El vocabulario: las palabras reales de la tienda

Se arma con una consulta que parte en palabras los nombres de los productos **visibles**, las marcas, las categorías visibles y las etiquetas, y cuenta cuántas veces aparece cada palabra (solo palabras de 3 letras o más):

```sql
select w, count(*)::int as n from (
  select regexp_split_to_table(busqueda, '[^a-z0-9]+') as w from productos where visible
  union all select regexp_split_to_table(busqueda, '[^a-z0-9]+') from marcas
  union all select regexp_split_to_table(busqueda, '[^a-z0-9]+') from categorias where visible
  union all select regexp_split_to_table(e.busqueda, '[^a-z0-9]+') from producto_etiquetas e
            join productos p on p.id = e.producto_id and p.visible
) x where length(w) >= 3 group by w
```

* La cuenta sirve para **desempatar**: si dos palabras están igual de cerca, gana la más usada (y si empatan, la de orden alfabético, para que dé siempre lo mismo).
* **Se guarda 5 minutos en memoria del servidor** (una sola carga aunque lleguen muchos pedidos juntos: se comparte la promesa). Es solo una ayuda: **si la consulta falla, se busca sin corregir** y la búsqueda sigue funcionando.
* Consecuencia honesta: un producto nuevo tarda hasta 5 minutos en entrar al vocabulario (sí se encuentra al instante por lo que escribió bien; lo único que tarda es que se *corrijan hacia* sus palabras).

### 4.4 Cómo se corrige una palabra

```ts
export function corregirPalabra(palabra: string, vocabulario: Vocabulario): string | null {
  if (vocabulario.palabras.length === 0) return null;
  // Lo escrito ya está como parte de alguna palabra (también "bater" de "bateria"): no se toca.
  if (vocabulario.palabras.some((v) => v.includes(palabra))) return null;
  const tolerancia = toleranciaDe(palabra.length);
  if (tolerancia === 0) return null;
  let mejor = null;
  for (const v of vocabulario.palabras) {
    if (Math.abs(v.length - palabra.length) > tolerancia) continue;
    const d = distanciaEdicion(palabra, v, tolerancia);
    if (d > tolerancia) continue;
    const veces = vocabulario.frecuencias.get(v) ?? 0;
    // más cerca gana; si empatan, la más usada; si empatan, la alfabética
    if (!mejor || d < mejor.distancia || (d === mejor.distancia && veces > mejor.veces) ||
        (d === mejor.distancia && veces === mejor.veces && v < mejor.palabra)) mejor = { palabra: v, distancia: d, veces };
  }
  return mejor?.palabra ?? null;
}
```

Reglas importantes:

1. **Si lo escrito ya existe (entero o como parte de una palabra), no se toca.** Así `bater` o `sams` (que la persona está tipeando) no se «corrigen» mientras escribe.
2. Palabras de 3 letras o menos: nunca se corrigen.
3. Si no hay nada parecido, no se inventa nada: `null`.
4. **Plurales**: no hay un algoritmo especial de plurales. Salen de la misma distancia: `cargadores` (10 letras, tolera 2) está a 2 de `cargador`; `baterias` está a 1 de `bateria`. Funciona para el castellano común (`-s`, `-es`); no cubre plurales irregulares. Si en el otro proyecto hace falta, se puede agregar un paso de «sacar la s / es final».

### 4.5 Se busca lo escrito **y** lo corregido

Cada palabra se busca con **las dos formas** (`original OR corregida`). Así **nunca se pierde un resultado exacto**: si la tienda tiene un producto que se llama «samsumg» (con el error), igual aparece. La pantalla de resultados avisa «Mostrando resultados para “samsung”. Escribiste “samsumg”» (`textoCorregido`).

## 5. La búsqueda en la base

Una condición **por palabra**; **todas** deben cumplirse (`and`), en cualquier orden. Cada palabra puede estar en **cualquiera** de estos lugares (`or`): nombre/código del producto, categorías, marcas, etiquetas ocultas, códigos de barra.

```ts
function dondeEsta(patron: string): string {
  return `(p.busqueda like ${patron} escape '\\'
          or exists (select 1 from producto_categorias pc join categorias c on c.id = pc.categoria_id
                      where pc.producto_id = p.id and c.busqueda like ${patron} escape '\\')
          or exists (select 1 from producto_marcas pm join marcas mk on mk.id = pm.marca_id
                      where pm.producto_id = p.id and mk.busqueda like ${patron} escape '\\')
          or exists (select 1 from producto_etiquetas et
                      where et.producto_id = p.id and et.busqueda like ${patron} escape '\\')
          or exists (select 1 from producto_codigos_barra cb
                      where cb.producto_id = p.id and lower(cb.codigo) like ${patron} escape '\\'))`;
}
```

* El patrón es `%palabra%` y **siempre va como parámetro** (`$2`, `$3`…), nunca pegado al SQL. Antes se escapan `%`, `_` y `\` (`escaparLike`), para que escribir «50%» no signifique «cualquier cosa».
* Las **etiquetas ocultas** (`producto_etiquetas`) son palabras que no se ven en el producto pero lo hacen encontrable (sinónimos, apodos, modelos compatibles). Es la forma más simple y controlable de enseñarle sinónimos al buscador.
* Los códigos de barra se guardan en su propia tabla (un producto puede tener varios).

### Orden por relevancia

En la lista completa y en las sugerencias se ordena por un puntaje que se suma palabra por palabra:

| Dónde coincide la palabra | Puntos |
|---|---|
| Al **principio de una palabra** del nombre | 4 |
| En cualquier parte del nombre | 3 |
| En una **marca** | +2 |
| En una **etiqueta** | +2 |
| En una **categoría** | +1 |

De cada palabra vale lo mejor entre lo escrito y lo corregido (`greatest`). A igual puntaje: primero lo que **tiene stock**, y después lo más nuevo. En las sugerencias el tope es de 6 productos.

## 6. El buscador «en vivo»

### 6.1 El endpoint `GET /api/buscar?q=…&s=<sucursal>`

* Valida el largo (más de 400 caracteres: error 400), resuelve la sucursal y arma como máximo **6 sugerencias**.
* Devuelve solo datos **públicos**: nombre, enlace, foto, precio ya formateado **por el servidor**, descuento, si hay stock, y a dónde lleva «Ver todos». **Nunca precios especiales (mayorista) ni datos de la persona**: por eso se puede guardar en caché compartida.
* Cabeceras: `Cache-Control: public, max-age=30, s-maxage=60, stale-while-revalidate=120` (la misma búsqueda no vuelve a tocar la base durante un minuto) y `X-Robots-Tag: noindex`. Los errores van con `no-store`.
* Lo que se escribe y **no tiene ninguna sugerencia** (de 4 letras o más) se anota en el historial **después** de responder (`after`), para no demorar.

### 6.2 El componente (`BuscadorEnVivo.tsx`)

* **Desde la 2.ª letra** (`MIN_LETRAS = 2`) y con una **espera de 250 ms** (`ESPERA_MS`) desde la última tecla: no se pide a cada letra.
* **Cancela el pedido anterior** (`AbortController`) si la persona sigue escribiendo, para que una respuesta lenta vieja no pise a una nueva.
* **Guarda las últimas 50 respuestas** en memoria (clave `sucursal|texto`): volver a una búsqueda ya hecha es instantáneo.
* **Teclado**: flechas arriba/abajo recorren las sugerencias (y «Ver todos» como última), Enter abre la elegida, Esc cierra. Tab hacia otro lado también cierra.
* **Accesibilidad**: el campo es un `combobox` (`aria-controls`, `aria-expanded`, `aria-activedescendant`, `aria-autocomplete="list"`), la lista es un `listbox` con `option`, y hay una región `aria-live` que anuncia «N sugerencias. Usá las flechas para elegir.».
* **Celular**: al tocar la lista se hace `preventDefault` en `onMouseDown` para que el campo **no pierda el foco**; si lo perdiera, el teléfono cierra todo antes de seguir el enlace. Toca afuera para cerrar (`pointerdown`).
* **Estados diseñados**: «Buscando…», sin resultados («No encontramos productos con “…”. Probá con otras palabras.»), y error («No pudimos traer las sugerencias. Tocá la lupa y buscamos igual.»).
* **Sin JavaScript**: es un `<form method="get" action="…" role="search">` con `<input type="search" name="q">`: Enter o la lupa llevan a la lista completa.
* Fotos: tamaño fijo (48×48), `loading="lazy"` y `decoding="async"`, y un texto «Sin foto» cuando no hay.

## 7. Historial de búsquedas

Cada búsqueda enviada (y las del buscador en vivo sin resultados) se anota con **cuántos resultados tuvo**, para el equipo: qué es lo más buscado y **qué se busca y no tenemos**. Privacidad:

* No se guarda quién buscó.
* Un texto que parece un dato personal (número largo, email, dirección web) **se descarta**.
* Hay un tope por sucursal y por minuto (contra quien quiera llenar el historial) y no se repite la misma búsqueda en vivo durante 10 minutos.
* Se conserva solo el último año largo (400 días).

## 8. Límites y seguridad (copiar estos topes)

| Qué | Tope |
|---|---|
| Largo del texto buscado | 200 caracteres (campo) / 400 (API) |
| Palabras por búsqueda | 8 |
| Largo de cada palabra | 40 letras |
| Letras mínimas para sugerir | 2 |
| Sugerencias | 6 (máximo absoluto 12) |
| Espera antes de pedir | 250 ms |
| Respuestas guardadas en el navegador | 50 |
| Vocabulario guardado en el servidor | 5 minutos |

* **SQL siempre con parámetros**; `%`, `_` y `\` escapados.
* **Todo lo que escribe la persona es dato, no orden**: se limpia, se acota y se compara; nunca se pega en el SQL ni en el HTML sin escapar (React ya escapa lo que se muestra).
* **El servidor decide los precios**: el navegador solo recibe el texto ya armado.
* La respuesta compartida **no puede contener nada que dependa de la sesión**.

## 9. Cómo llevarlo a otro proyecto (checklist)

1. **Base de datos**
   * Agregar `busqueda text generated always as (lower(translate(...))) stored` a cada tabla que se busque (productos, marcas, categorías, etiquetas…). Adaptar las letras del `translate` al idioma.
   * Tabla de **etiquetas** (`producto_etiquetas`: `producto_id`, `etiqueta`, `busqueda` calculada) y, si hace falta, de **códigos de barra**.
   * Índice `text_pattern_ops` sobre las columnas `busqueda` chicas (marcas, etiquetas, códigos). Ojo: solo ayuda a las búsquedas **por prefijo**; las de tipo `%palabra%` no lo usan (ver el punto de rendimiento en la sección 10).
2. **Código**: copiar `texto.ts` y `buscador-inteligente.ts` **sin cambios** (solo cambian los nombres de tablas en `cargarVocabulario`).
3. **Consulta**: adaptar `dondeEsta`, `condicionesDePalabras`, `puntajeDePalabras` y `sugerirProductos` a las tablas del otro proyecto (los puntos de la relevancia son una decisión de negocio: ajustar).
4. **Endpoint**: copiar `/api/buscar`; cambiar `resolverSucursal` por lo que corresponda (o sacarlo si no hay sucursales) y asegurarse de que **no salga ningún dato privado**.
5. **Componente**: copiar `BuscadorEnVivo.tsx`; cambiar textos, íconos y estilos. Mantener: espera, cancelación, caché corta, teclado, `aria-*` y el `preventDefault` del foco.
6. **Pruebas** (copiar `buscador-inteligente.spec.ts` y agregar):
   * Las dos limpiezas (SQL y código) dan lo mismo con tildes, mayúsculas y ñ.
   * Una letra cambiada / de más / de menos / al revés se corrige.
   * Palabras de 3 letras o menos no se tocan; lo escrito parcialmente (`bater`) no se toca.
   * Entre dos parecidas gana la más usada; si empatan, la alfabética.
   * Se busca original **y** corregida; con dos productos, uno exacto y otro corregido, aparecen los dos.
   * `%`, `_` y `\` escritos por la persona valen por sí mismos.
   * La respuesta de `/api/buscar` no contiene precios especiales.
   * Teclado: flechas, Enter, Esc, y que tocar la lista en el celular no cierre antes de abrir el enlace.
7. **Con datos reales**: probar con las 20 búsquedas más comunes del negocio y con errores típicos de tipeo, y ajustar etiquetas (sinónimos) y puntajes.

## 10. Limitaciones (para no prometer de más)

* **No entiende significados ni sinónimos por sí solo**: «celu» no es «celular» (porque «celu» está dentro de «celular» y no se corrige, pero tampoco hay un diccionario de sinónimos). Los sinónimos se cargan como **etiquetas ocultas**.
* **Palabras de hasta 3 letras no se corrigen** (a propósito).
* **Un error de más de 1 letra (4–7) o de 2 letras (8 o más) no se corrige**: se prefiere no corregir antes que equivocarse.
* **El vocabulario se refresca cada 5 minutos por servidor**: en la nube, cada instancia tiene el suyo.
* **Rendimiento**: `like '%palabra%'` **no usa índice** (el índice de prefijo solo ayuda cuando se busca desde el principio). Con unos pocos miles de productos anda bien (es lo que se probó acá); con cientos de miles hay que pasar a `pg_trgm` con índice GIN o a un motor de búsqueda. La corrección recorre todo el vocabulario por cada palabra: con decenas de miles de palabras distintas conviene un índice de vecinos (BK-tree) o limitar por primera letra.
* **El idioma**: las tildes y la lista de letras son del castellano. Para otro idioma, cambiar el `translate` y la limpieza **juntos**.
* **Sin ranking por popularidad ni por ventas**: el orden es por coincidencia, luego stock, luego novedad.
