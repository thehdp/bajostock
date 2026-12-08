---
name: repa-interfaz
description: "Reglas de interfaz de Alberto: botones (texto, color, orden, confirmaciones), formularios, mensajes de error, semáforos de estado, listas y textos. Usar al crear o cambiar cualquier pantalla, botón o formulario, en web o en programas."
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
- Toda acción que guarda o copia confirma: un aviso o el propio botón ("¡Copiado!").
- Los botones de copiar copian el valor listo para pegar, sin etiquetas ni formato.
- Táctiles: mínimo 44 px de alto.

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
