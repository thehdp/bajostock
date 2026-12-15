---
name: repa-datos
description: "Reglas de Alberto para cargar, corregir o investigar datos de negocio: compatibilidades (vidrios, pines, baterías), códigos, medidas, precios, catálogos, importaciones, duplicados y faltantes. Usar antes de agregar, fusionar o cambiar cualquier dato."
---
<!-- GENERADO POR MasterRepos (reglas/skills/general/repa-datos). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Datos: nunca inventar

Mis apps se usan para vender piezas y cobrar plata: un dato mal cargado cuesta una venta equivocada.

- Nunca inventes un dato: medida, código, precio, pines, número de operación, mAh. Si no se sabe, el campo queda vacío o ausente; nunca un valor por defecto. Un número inventado dice "sé" y es mentira.
- Nunca deduzcas un código o un dato "por analogía" con otro modelo.
- Lo dudoso se ve: se marca (REVISAR / dudoso) con el motivo, y nunca se muestra como confirmado.
- En los tests, nada puede salir "OK" y mal: si no es seguro, va a revisar.
- Lo no verificado arranca en el estado más conservador. Solo pasa a confirmado con una confirmación explícita.

## De dónde sale cada dato
- Jerarquía de fuentes, de mayor a menor: lo que yo confirmo con la pieza en la mano o con el proveedor real > número de parte / service pack > ficha del fabricante > listados de vendedores > parecido de nombre (este no vale nada por sí solo).
- Si la web contradice un dato mío, no lo pises: avisá la contradicción y anotala en el origen del dato.
- Cada dato lleva su procedencia (de dónde salió y si lo confirmé yo).
- Antes de usar un dato como evidencia, preguntate qué describe: ¿el vidrio o el módulo?, ¿el cuerpo o la pantalla?, ¿la pieza o el teléfono?
- Que coincida una medida, los mAh o los pines habilita a investigar, no a juntar.
- Investigá primero (varias búsquedas, leé las páginas, guardá los links) y preguntame solo lo que no está publicado. Reportá lo que apunta a un lado, lo que apunta al otro y lo que no se pudo conseguir.

## Duplicados, faltantes y orden
- Un comparador difuso propone y yo decido: nunca juntes registros por parecido sin que lo confirme.
- Normalizar (mayúsculas, acentos, sufijos) sirve para comparar, nunca para cambiar lo que se muestra.
- Antes de investigar un "faltante", comprobá que falta de verdad (comparando nombres normalizados) y que el producto existe con ese nombre.
- Lo que descarto ("ese no lo trabajo") se registra igual que lo que se agrega.
- El orden que defino en los datos es el que se muestra. Para compactar, no reordenes.
- Lo que no encaja en ninguna regla va a un grupo visible (SIN IDENTIFICAR, SIN SECTOR) con su cantidad: nunca se reparte adivinando ni se descarta en silencio.
- Al corregir un error de datos, volvé a verificar todo el grupo afectado, también el que diste por bueno.

## Registros que no se tocan
- Lo que tiene valor legal o contable (una ficha firmada por el cliente, un movimiento de plata) no se edita ni se borra: se anula y se rehace, con historial de quién y por qué. El servidor lo bloquea, no solo la pantalla.

## Números
- Cada número lleva su universo en la etiqueta ("Personas en total" vs "Con nombre y teléfono").
- Si digo que un número está mal, primero desglosalo y verificá; recién después cambiá código. Si no lo podés reproducir, mostrá todas las formas de contar que probaste.
- Las tablas de referencia (cotizaciones, códigos de área, CBU) van como archivos de datos con su fuente, no dentro del código. Con datos nuevos, verificá que la tabla cubra el rango y avisá el impacto si no ("177 compras, 36 % del total").

## Datos reales vs. de ejemplo
- Ejemplos, docs, tests, capturas y fotos del manual: siempre con datos inventados que ejerciten el mismo caso. Nunca copies datos reales de clientes "como ejemplo".
- Para probar, usá un archivo de ejemplo versionado con datos ficticios y los casos borde (vacíos, duplicados, formatos mixtos, lo que no entra).
