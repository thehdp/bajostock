---
name: repa-web-escalar
description: "Cómo preparar las webs de Alberto para miles de usuarios y para sistemas con varios talleres o sedes (multi-tenant). Usar al diseñar funciones nuevas, tablas, listas, trabajos pesados o cualquier cosa que comparta datos entre talleres."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-escalar). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Escalar y varios talleres

## Preparado para escalar (miles de usuarios, no unos pocos)
- Cada función se piensa para miles de personas a la vez. Simple no quiere decir que no escale.
- Servidor sin estado: nada guardado en memoria entre pedidos. Sesiones, límites de intentos, cachés y colas van en la base o en Redis, para que Vercel pueda multiplicar instancias.
- Base: índice en todo lo que se busca, filtra u ordena; paginación y `limit` siempre; nunca traer todo para filtrar en el código; nunca una consulta por cada fila (N+1); conexión por el pooler.
- El trabajo pesado (procesar imágenes en lote, mails masivos, reportes, IA) va fuera del pedido del usuario: en tandas o en cola, y que se pueda retomar.
- Archivos e imágenes servidos desde R2 con caché, no pasando por la función.
- Páginas públicas estáticas o cacheadas; lo dinámico, solo donde hace falta.
- Límites de pedidos y topes (tamaño, cantidad) en todo endpoint público.
- Si el sistema puede llegar a tener varios clientes, talleres o sedes, se diseña así desde el día uno: agregarlo después obliga a migrar todo.
- Antes de lanzar algo de mucho uso, medí con datos de volumen realista y decime cuánto costaría en Vercel y Neon cada 1.000 usuarios.

## Sistemas con varios talleres o sedes
- Toda tabla de negocio lleva el id del taller o sede (`not null`, con índice), y toda consulta filtra por el de la sesión.
- Todo id que llega del navegador se verifica que sea del taller. Si no lo es: 404, como si no existiera.
- Los flujos públicos sin sesión sacan el taller del registro, nunca de un parámetro.
- Cuando dos talleres interactúan, primero se define qué ve cada lado; nunca datos del cliente del otro.
- Cada función nueva se prueba con dos talleres: uno no puede ver ni tocar lo del otro.
- Un cambio se aplica a todas las sedes, salvo que pida lo contrario.
