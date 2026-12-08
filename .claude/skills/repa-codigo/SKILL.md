---
name: repa-codigo
description: "Buenas prácticas de código de Alberto: estilo, estructura, fuente de verdad, manejo de errores, plata y formatos (pesos, dólares, DNI, fechas), tests y comandos. Usar al escribir, refactorizar o revisar código en cualquier proyecto."
---
<!-- GENERADO POR MasterRepos (reglas/skills/general/repa-codigo). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Código

## Buenas prácticas, siempre
- Tipado estricto (TypeScript `strict`; en Python, type hints) y chequeo de tipos antes de cada commit.
- Un formateador y un linter configurados en el proyecto.
- Tests automáticos de lo que importa (reglas de negocio, plata, permisos, seguridad) y CI en GitHub Actions en cada push: tipos, tests, build y auditoría de dependencias en 0 vulnerabilidades.
- Capas separadas: datos, lógica, interfaz y rutas finas.
- Nombres claros, funciones cortas con una sola responsabilidad, nada duplicado.
- Errores manejados en cada borde (red, base, archivos); nunca un `catch` vacío.
- Configuración por variables de entorno, validada al arrancar.
- README al día: cómo correrlo, qué variables usa (solo nombres) y cómo probarlo.
- Simple no quiere decir improvisado: lo simple también tiene que escalar (ver "Preparado para escalar").

## Las 5 preguntas antes de dar código por bueno
Vale para todo código: el que escribe Claude, el que viene de otra IA y el copiado. Si alguna da "no", se corrige antes de subir.
1. **¿Se puede explicar línea por línea?** Si no se entiende por qué está, no entra.
2. **¿Existen de verdad las librerías y funciones que usa?** Comprobado en la documentación oficial, con la versión que tenemos.
3. **¿Tiene sentido para el negocio?** Que compile no alcanza: que sea justo y correcto para el usuario (ej.: los pedidos se atienden por orden de llegada, no el último primero).
4. **¿Aguanta miles de usuarios?** Búsquedas con índice, nada de recorrer listas enteras, sin consultas por cada fila (ver `repa-web-escalar`).
5. **¿Lo entiende otra persona en 6 meses?** Retornos tempranos en vez de `if` anidados, nombres claros, funciones cortas.

## Simple
- Lo más simple que funcione: pocos archivos, sin abstracciones de más, sin frameworks ni dependencias "por si acaso". Biblioteca estándar antes que un paquete.
- Dependencias mínimas, con versión exacta (sin `^`) y una línea de por qué se agregó. Evitá las que traen binarios nativos si complican el empaquetado o el deploy.
- Antes de sumar una herramienta, comprobá que sirve para la forma del proyecto. Las configuraciones que se commitean son portables, sin rutas absolutas de tu máquina.

## Estilo
- Nombres del dominio y comentarios en español.
- Los comentarios explican el porqué: regla de negocio, pedido mío (con fecha), excepción deliberada o workaround. Así nadie "arregla" una decisión.
- El código nuevo sigue el estilo del que lo rodea.
- Antes de escribir algo, buscá si ya existe un helper o componente (formato de plata y DNI, tablas, filtros). Nunca dos implementaciones de lo mismo.
- La lógica pura va separada de la interfaz, para poder probarla sola.
- Un archivo de más de ~400 líneas se divide por tema.
- Textos de marca y textos legales en un solo lugar del código, con la fecha de última modificación de los legales.

## Fuente de verdad
- Un archivo generado nunca se edita a mano: lleva el encabezado "GENERADO, no editar"; se edita la fuente y se regenera. Un test comprueba que lo generado coincide con la fuente.
- Reglas de negocio y números (topes, tolerancias, porcentajes) en constantes o configuración con nombre, no en el medio del código.
- Las opciones por caso van en la configuración o el registro, no en `if (id === 'x')`. Nada de casos especiales hardcodeados donde va una regla general.
- Si el mismo algoritmo existe dos veces (ej.: Python y JS), un comparador corre los dos sobre el mismo archivo en cada cambio, incluidos formatos de números y desempates.

## Al cambiar o sacar algo
- Borrá el código muerto. Al sacar una función, sacá también su CSS, JS, eventos y los textos que la mencionan.
- Al agregar una opción, cablearla de punta a punta: comprobá con búsqueda que se usa en la llamada real.
- Cambios masivos o destructivos de datos: backup, guardar lo nuevo, verificar, y recién ahí borrar lo viejo. Que se pueda retomar si se corta.

## Errores y fallas
- Nunca fallar en silencio. Lo que falla tiene que verse (job rojo, aviso, log).
- Al usuario nunca el error técnico crudo: mensaje claro y el detalle en un log de diagnóstico, sin datos sensibles y con el código exacto.
- Todo lo que depende de afuera (red, servidor, almacenamiento) tiene timeout y falla seguro: no rompe la app ni borra lo anterior (queda la caché).
- Fallar cerrado en lo que protege plata o recursos pagos. Fallar abierto en defensas opcionales.
- Todo acceso a algo que puede no estar (localStorage, portapapeles, un componente del sistema) va dentro de try/catch con alternativa.

## Plata, fechas y formatos
- Plata en enteros (centavos) y siempre con su moneda. Los montos los calcula el servidor.
- La cotización del dólar se guarda en el momento de la operación; nunca se recalcula después.
- Un solo módulo de formato: pesos sin centavos (`$ 1.250.000`), dólares con coma decimal y sin ",00" (`US$ 99`, `US$ 2,50`), DNI con puntos (`30.123.456`), CUIT con guiones (`20-30123456-7`), fechas `dd/mm/aaaa` en hora de Buenos Aires (una lectura del 31/10 a las 23:30 es de octubre). Lo que se guarda es el número limpio.
- Leer datos reales: las columnas se buscan por nombre normalizado (no por posición) y se aceptan las variantes de formato que aparecen (`1.500,50` y `1,500.50`, teléfonos con 0, 15 o +54 9), documentadas con ejemplos inventados.
- Ordenamientos con desempate determinista.
- Fechas "del día" (`AAAA-MM-DD`) armadas con la fecha local, nunca con `toISOString()` ni `new Date("AAAA-MM-DD")` (se leen en UTC y corren el día). Para sumar días, cambiá la fecha, no sumes 86.400.000 ms. Probá un caso a las 00:30 y uno a las 23:30.

## Tests
- Tests que no dependen de la fecha, la hora ni del estado que dejó otro test.
- Cada falla real se guarda como caso de regresión.

## Comandos
- Rutas absolutas; nada de `cd` encadenado.
- No uses `pkill -f` si puede matar tu propia terminal: guardá el PID y cerralo con `kill`.
- Scripts con la herramienta de escritura de archivos, no con heredocs. Antes de reemplazar texto, verificá que el patrón aparezca una sola vez, y después de editar un archivo grande, compilá o chequeá tipos.
- Archivos temporales, capturas y scripts de prueba fuera del repo. No dejes servidores de prueba corriendo.
