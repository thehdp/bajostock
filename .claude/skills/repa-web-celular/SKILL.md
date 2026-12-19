---
name: repa-web-celular
description: "Reglas de celular primero para las webs de Alberto: anchos a probar, tablas a tarjetas, grillas, botones en celular, navegación, iOS. Usar al crear o cambiar cualquier pantalla web."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-celular). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Celular primero

- Lo uso sobre todo desde el celular. Probá en 320, 390 y 430 px, con el celular acostado, en tablet (768) y en compu (1024 y 1440 px). En ninguno puede haber scroll horizontal (`scrollWidth ≤ clientWidth`) ni nada cortado. Lo que se arregla en una vista se prueba en la otra.
- Probá con datos largos (nombres, emails, varios ítems) y con la pantalla vacía.
- Tablas: en celular pasan a tarjetas; las anchas van dentro de un contenedor con scroll propio. Las etiquetas largas parten en varias líneas.
- Estilos por vista con `@media`; nunca `style=` en línea sobre celdas o botones.
- Grillas con `repeat(N, minmax(0, 1fr))` (nunca `1fr` a secas) y `min-inline-size: 0` en los hijos. Textos largos con `overflow-wrap`, sin cortar palabras. Elementos lado a lado con `gap` explícito; si no entran, se apilan.
- En celular, navegación en barra inferior (respetando `safe-area-inset`); en compu, barra lateral. Formularios largos por pasos o secciones plegables, con el botón principal siempre visible.
- Grupos de botones en celular: grilla de 2 columnas, la acción principal arriba a todo el ancho, el resto de a dos con el mismo tamaño, separación de 10 px. Si queda uno solo, ocupa todo el ancho. La acción principal al alcance del pulgar. Una barra fija nunca tapa el pie.
- Campos con letra de 16 px o más (evita el zoom de iOS). En iOS, `select` en lugar de `datalist`.
- Claro y oscuro según el sistema, salvo que la marca diga otra cosa.
