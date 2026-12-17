---
name: repa-funcion
description: "Cómo construir una función o cambio grande en los proyectos de Alberto: plan antes de tocar código, requisitos verificables (cuando… / si…), tareas chicas, tests primero, verificación completa y memoria del proyecto. Usar cuando el pedido toca varios archivos, datos guardados, plata o permisos, o cuando Alberto pide algo nuevo que no es un arreglo chico."
---
<!-- GENERADO POR MasterRepos (reglas/skills/general/repa-funcion). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Funciones grandes: plan, requisitos, tareas, verificación

Un arreglo chico y obvio se hace directo. Todo lo demás sigue estos pasos; cada uno deja algo que Alberto puede revisar.

## 1. Entender antes de planear
- Leé el `CLAUDE.md` del proyecto, su memoria (`docs/estado.md`) y el código que se toca.
- Listá los **supuestos** que estás haciendo y preguntá lo que falte (de a una pregunta, como dice el núcleo). Nunca inventes una regla de negocio para seguir.

## 2. Requisitos que se puedan comprobar
Escribilos en `docs/specs/NNN-nombre.md`, con frases de una sola conducta:
- **Siempre:** "El total se muestra en pesos sin centavos."
- **Cuando** pasa algo: "Cuando el cliente confirma el pedido, el sistema descuenta el stock."
- **Si** algo sale mal: "Si el pago es rechazado, el pedido queda pendiente y se le avisa al cliente."
- **Mientras** dura un estado: "Mientras se procesa el pago, el botón queda deshabilitado."

Cada frase se convierte en un test o en una prueba a mano. El "si… entonces" obliga a pensar en los errores, que es lo que más se olvida. Solo el **qué** y el **por qué**: nada de archivos ni tecnologías todavía. Sumá los casos borde (vacío, repetido, muy grande, medianoche, dos personas a la vez).

## 3. Plan y tareas
- Plan corto: qué archivos cambian y por qué, qué decisión se tomó y qué alternativa se descartó, cómo se prueba cada requisito.
- Tareas en orden (máximo 10), cada una con "Hecha cuando: …".
- **Se muestran a Alberto y se espera su OK** antes de escribir código, si el cambio toca datos guardados, plata, permisos o algo difícil de deshacer.

## 4. Construir de a una tarea
- Primero el test que falla, después el código que lo hace pasar. Nunca se da una tarea por hecha con tests en rojo.
- Un cambio de lógica por vez; así se sabe qué cambio produjo qué efecto.
- Si el plan resulta imposible o equivocado, se para y se avisa: no se improvisa otra solución en silencio.

## 5. Verificar como un usuario nuevo
- Recorrido completo: crear, editar, borrar, **recargar la página** y comprobar que todo sigue ahí.
- Valores incorrectos, búsquedas sin resultados, acciones repetidas y doble clic.
- Estados de carga, vacío, error y sin resultados.
- Celular y PC, con la consola sin errores.
- Cada rol con su propia cuenta (lo que ve y lo que puede hacer).
- Recorré la lista de requisitos uno por uno y anotá cómo se comprobó cada uno. Para cambios grandes o delicados, que la revisión la haga un agente aparte que no escribió el código.

## 6. Cerrar
- Actualizá `docs/estado.md` (máximo ~50 líneas): estado actual, decisiones con su porqué y errores a evitar. Lo que se vuelve regla permanente pasa al `CLAUDE.md` del proyecto. Nunca claves ni datos personales en esos archivos.
- Si los requisitos cambian después, primero se actualiza la spec y después el código: la spec queda viva y sigue siendo la referencia.
- Reporte a Alberto según el núcleo: qué cambió, cómo se probó, qué decidiste vos y qué queda pendiente.
