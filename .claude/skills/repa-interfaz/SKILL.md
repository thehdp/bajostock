---
name: repa-interfaz
description: "Reglas de interfaz de Alberto: botones (texto, color, orden, confirmaciones, forma y separación), orden visual, revisión de todas las vistas, formularios, mensajes de error, semáforos de estado, listas y textos. Usar al crear o cambiar cualquier pantalla, botón o formulario, en web o en programas, y al revisar si una pantalla está ordenada."
---
<!-- GENERADO POR MasterRepos (reglas/skills/general/repa-interfaz). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Interfaz

## General
- Textos en español rioplatense ("tocá", "cargá", "elegí"), sin jerga. Toda la app traducida, también los errores y las herramientas de terceros embebidas.
- Lo más usado va arriba o primero, aunque no sea el orden "lógico".
- Sacá lo redundante: si dos cosas sirven para lo mismo, queda una.
- Cada pantalla muestra solo lo que se puede hacer en ese estado (ej.: si la licencia ya tiene 2 PCs, no ofrecer agregar otra).
- Mis capturas y referencias se siguen al pie de la letra: posición, orden, colores y textos. Un HTML o diseño de referencia se respeta tal cual.
- Colores: solo los de la marca del proyecto (sacalos del logo), como variables o tokens. Nada de colores sueltos.
- Imágenes con su proporción real, nunca estiradas.
- Íconos importantes con imágenes, no emojis. Banderas con `flag-icons`: en Windows el emoji de bandera sale como dos letras.
- Nombres y textos de marca, tal cual los dicto. El crédito es "Creado por EL REPA PROJECTS" (siempre con C).

## Botones
- Dicen lo que hacen, con el mismo nombre en todas las pantallas. El ícono acompaña al texto, no lo reemplaza.
- El texto se lee entero, nunca cortado: si no entra, dos líneas o más ancho. Medí el texto antes de fijar un tamaño.
- Una sola acción principal por pantalla o tarjeta, destacada con el color de la marca. Las secundarias, más discretas.
- Orden: la más usada primero y las destructivas al final.
- Destructivas (borrar, anular, bloquear, quitar) en rojo, con una confirmación que dice qué se pierde y que no se puede deshacer. Las irreversibles piden escribir una palabra (BORRAR) o tildar una casilla.
- Borrado puntual además de "borrar todo". En listas numeradas, al borrar se renumera.
- Deshabilitado se ve apagado, no escondido, y dice por qué (ej.: "no alcanza el stock").
- Mientras una operación corre: deshabilitar lo que choca y mostrar progreso. Al terminar, estado claro (listo / error / cancelado).
- Toda lista o búsqueda tiene sus cuatro estados diseñados: cargando, vacío (con qué hacer), error (con reintentar) y sin resultados.
- Un doble clic nunca duplica nada: el botón se bloquea al primer toque y el servidor ignora el pedido repetido.
- Toda acción avisa su resultado con un aviso emergente (ver «Toda acción avisa»); copiar puede avisar también en el propio botón ("¡Copiado!").
- Los botones de copiar copian el valor listo para pegar, sin etiquetas ni formato.
- Táctiles: mínimo 44 px de alto.

## Botones: forma y separación (regla de Alberto, 12/12/2026)
Problema que se repitió en varios proyectos: botones **demasiado redondos** (sobre todo los chicos) y botones **pegados** unos con otros. Ninguno de los dos se vuelve a ver.
- **Forma:** esquinas **suaves, no redondas**. Radio de **6 a 8 px** en botones y campos, y de **12 px** en tarjetas y ventanas. Nunca en forma de píldora (`999px`, `50%`) en un botón con texto, ni en los chicos. La excepción es un botón de solo ícono que tiene que ser circular (el avatar): se marca con `data-redondo`.
- Las **pastillas de estado** (etiquetas "OK", "Atrasado") no son botones y pueden ser redondeadas, pero **no se pueden tocar**: si se tocan, pasan a ser botones y valen estas reglas.
- **Un solo radio por tipo de elemento en todo el proyecto**, guardado como variable (`--radio-boton`, `--radio-tarjeta`). Nada de valores sueltos pantalla por pantalla.
- **Separación:** entre dos botones, **al menos 8 px**, **12 px o más** entre grupos de botones, siempre con `gap` (no con márgenes sueltos). Dos botones nunca se tocan, ni al lado ni apilados. No existe el "grupo pegado" salvo que yo lo pida.
- **Misma fila = mismo tamaño:** los botones de un mismo grupo tienen la misma altura, el mismo radio y la misma alineación. Si no entran en una fila, se apilan (de a uno, todo el ancho) o pasan a grilla de 2 columnas (ver `repa-web-celular`), nunca se achican hasta pegarse.
- **Los botones de una tarjeta o fila** van alineados al mismo borde (todos a la derecha, o todos a la izquierda) y en la misma línea, no desparramados.
- **Escala de espacios:** solo múltiplos de 4 px (4, 8, 12, 16, 24, 32), guardados como variables. Respiro uniforme dentro de las tarjetas y entre secciones.
- **Más ordenado:** menos botones a la vista. Cada pantalla, una acción principal destacada; lo demás, secundario o dentro de un menú. Si hay más de 3 acciones en una fila, se agrupan.

## Revisar las vistas (siempre)
- Cuando toco cualquier pantalla, **reviso también las vistas que comparten esos componentes y las de alrededor**, no solo la que me pidieron. Dejo cada una **más ordenada de cómo la encontré**.
- Antes de entregar un cambio visual: recorro **todas las pantallas del proyecto** en 320, 390, 430, 768, 1024 y 1440 px, en claro y oscuro si hay, con **capturas reales** que miro yo antes de mandarlas.
- Corro el **chequeo automático de botones** (`revision-visual.md`, en esta misma carpeta): no puede devolver nada. Cada falla se vuelve un test.
- Lista de control visual de cada pantalla: botones (radio, separación, alineación, tamaño), espacios parejos, una sola acción principal, textos sin cortar, nada pegado al borde, lo plegado se nota que se toca.
- Si encuentro algo desordenado que no era parte del pedido, lo **arreglo si es chico** o lo **anoto en el reporte** como pendiente. No lo dejo pasar en silencio.
- Una regla visual nueva se aplica en **todas las pantallas** que alcanza, no solo en una.

## Volver atrás conserva el estado (regla de Alberto, 14/12/2026)
Si busco o filtro algo (producto, cliente, pedido, deudor, lo que sea), entro a un resultado y toco **atrás**, tiene que volver **exactamente como estaba**: mismo texto buscado, mismos filtros y orden, misma página y mismo punto de la lista. Nunca reiniciar el buscador ni mandarme a la lista vacía.
- **El estado de la lista vive en la dirección (URL)**: `?q=…&estado=…&orden=…&pagina=2`. Cada cambio de filtro o página se escribe ahí (mientras se tipea, con `replaceState` y espera de ~300 ms, para no llenar el historial de una entrada por letra). Así atrás, adelante, recargar y copiar el link funcionan solos.
- **Entrar al detalle es una navegación común** (un link o `push`), no un reemplazo de la lista. El botón «Volver» de la pantalla usa el historial (`history.back()` / `router.back()`) cuando vengo de la lista; si entré directo al detalle, cae en la lista **con sus últimos filtros**, no vacía.
- **Posición:** al volver se restaura el scroll. Si la lista se cargó por pedido, se guardan los resultados en una caché corta (SWR o similar) para que reaparezcan al instante, sin spinner desde cero. En una app sin router, guardar `scrollY` y el estado en `sessionStorage` por dirección.
- **Paneles y ventanas de detalle** (modal, cajón lateral): abrirlos con una entrada de historial para que **atrás los cierre** y deje la lista como estaba; nunca que atrás salga de toda la pantalla.
- **Datos personales no van en la URL** (DNI, email, teléfono, nombre de cliente en un buscador de clientes): se guardan en `sessionStorage` (por pestaña) y se restauran al volver. Lo mismo si la búsqueda es de acceso restringido.
- **Apps de un solo HTML** (las de mostrador): el estado va en el hash o en `sessionStorage` y se restaura al cargar.
- Al abrir la lista desde el **menú** arranca limpia a propósito. Siempre hay un botón visible «Limpiar» para empezar de cero.
- **Prueba obligatoria en cada buscador o lista:** buscar, filtrar, pasar a la página 2 y bajar; entrar a un ítem; tocar atrás → mismo texto, filtros, página y scroll; tocar adelante y recargar → igual. En celular también (el gesto de atrás del teléfono). Va como test (Playwright).

## Formularios
- Si falla la validación, no se borra lo escrito. El error va al lado del campo y dice qué falta.
- Debajo de los campos que no son obvios, una ayuda corta que explique qué pasa ("se descuenta de tu stock; si lo quitás, vuelve").
- Los formularios de edición se precargan con lo ya guardado.
- No exijas datos que el usuario puede no tener en el momento; lo que no es imprescindible, opcional.
- Cancelar con cambios pide confirmación.
- Lo editable se edita al tocar "Editar"; si no, queda fijo. Siempre se puede corregir lo cargado.
- Archivos: arrastrar o elegir, no pegar texto.
- Si hay que pegar datos de otro sitio, la caja acepta el formato tal cual se copia del origen, con link al origen y botón para restaurar lo original.
- Un contador nunca queda negativo (queda en 0).

## Toda acción avisa con un aviso emergente (regla de Alberto, 14/12/2026)
**Ninguna acción queda muda.** Después de tocar un botón, tiene que aparecer un aviso emergente (pop-up) que dice qué pasó, en el mismo idioma de siempre: «Se guardó correctamente», «Agregado al carrito», «Se envió», «Se borró», «Copiado». Si falló, también avisa, y dice qué hacer.
- **Dos clases de aviso:** el **de resultado** (después de la acción, no frena nada) y el **de confirmación previa** (antes de la acción, solo si es destructiva o irreversible: ver «Botones»).
- **El de resultado es un aviso que aparece y se va solo** (toast): arriba o abajo y centrado en celular, ~4 s, con botón de cerrar, sin tapar el botón que se acaba de tocar y sin pedir otro toque para seguir. Los de error **no se van solos** hasta que se cierran. Una sola implementación reutilizable por proyecto (no un `alert()` suelto en cada pantalla).
- **Lleva la acción siguiente cuando existe**: «Agregado al carrito · **Ver carrito**», «Se guardó · **Ver**», «Se borró · **Deshacer**» (si se puede deshacer).
- **Se escribe con el nombre de lo que se hizo**, no genérico: «Se guardó el cliente», «Se cargó el pago de $ 20.000», no solo «Éxito». Nunca «Operación exitosa».
- **Verde con ✓** para ok, **rojo con ✕** para error, **ámbar con !** para revisar: color + símbolo + texto, nunca solo color.
- **Accesible:** región `aria-live="polite"` (los errores `assertive`); el lector de pantalla lo anuncia.
- **Solo después de que el servidor confirmó**: el aviso de «guardado» sale con la respuesta real, no al tocar el botón. Si la acción falla, no hay «guardado» falso. Si se hizo la mitad, se dice por separado (ver «Mensajes y estados»).
- **Aplica a todo lo que cambia algo**: guardar, crear, editar, borrar, enviar, agregar al carrito o quitar, cargar un pago, copiar, subir un archivo, cambiar un estado, iniciar y cerrar sesión, cambiar la contraseña. Lo que solo mira (buscar, abrir una ficha) no avisa.
- **No se apilan sin límite**: máximo 3 a la vez; los repetidos se juntan («Agregado al carrito ×2»).
- **Prueba obligatoria** (Playwright): por cada acción nueva, que el aviso aparece con el texto esperado, que no aparece si el servidor falla (aparece el error), y que se ve completo en 320 y 1440 px.

## Mensajes y estados
- Claros y accionables: qué pasó y qué hacer. Nunca códigos técnicos.
- Si una operación tiene dos partes y una falla, decilo por separado ("Se sorteó, pero no se guardó el historial: …").
- Lo dudoso se marca al lado del dato que afecta, no en un log.
- Lo que todavía no está hecho dice "PRÓXIMAMENTE": no se esconde ni se inventa.
- Los textos no prometen certezas que la app no tiene.
- Los estados nunca se muestran solo con color: color + texto + símbolo. Verde = ok, ámbar = revisar, rojo = problema, gris = no se puede medir o modelo único.
- Si algo está plegado, que se note que se toca para abrir.
- Los documentos imprimibles (fichas, constancias) se prueban también en la vista de impresión.
- Listas largas: búsqueda en vivo (sin tildes, en cualquier orden, tolerante a formatos de teléfono y DNI) y paginación. Lo accionable arriba; el resto resumido, nunca escondido.
