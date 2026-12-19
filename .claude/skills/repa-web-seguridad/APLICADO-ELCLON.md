# Seguridad aplicada en ELCLON, para llevar a otro proyecto

Resumen de lo que se agregó y se verificó en las auditorías del 18 y 19/12/2026 (V0.121.32 a V0.122.0). Está escrito para copiar el criterio a otra web de EL REPA con base Postgres, Vercel y panel con equipo. Lo específico de ELCLON (nombres de archivos) está entre paréntesis.

## 1. Cómo se auditó
1. Se leyó el código y la configuración (Vercel, variables, cron), sin tocar nada.
2. Se midió con la app compilada en local y un catálogo de 2.000 productos: consultas a la base por página, y carga con 1, 10, 50 y 150 visitantes a la vez.
3. Se escribió el informe (hallazgos con impacto, esfuerzo y corrección) y recién después se aplicó, con test por cada cosa.
4. Nada contra producción en ráfaga ni con datos reales. Los tests usan direcciones de red de documentación (203.0.113.x) y datos inventados.

## 2. Lo que se agregó

### Base y entornos
- **La base solo la toca producción:** si `VERCEL_ENV` no es `production`, no se conecta, no migra y el paso previo del build no hace nada (`baseHabilitada`). Antes cada rama subida corría las migraciones contra la base real. Además, la variable de la base va solo en «Production» en Vercel.
- **Pooler:** el arranque deja en el registro una línea que dice solo sí o no (nunca la dirección) para confirmar que la conexión pasa por el pooler.
- Interruptores de importación y limpieza que corren en cada publicación quedan en «no» cuando ya cumplieron.

### Ingreso y cuentas
- Topes exactos en la base (`intentos_login`) por documento y por red, y mismo mensaje y mismo tiempo exista o no la cuenta.
- **Cuentas sin contraseña** (importadas): las que tienen cuenta corriente o precio mayorista nunca entran con «cualquier clave», solo con enlace de activación del equipo. Para el resto, tope de toda la tienda por día (aviso a los 150, freno a los 500).
- Registro: 10 por red y por hora y 300 por día en toda la tienda.
- «Olvidé mi contraseña»: un solo email por cuenta, después soporte por WhatsApp.
- Pedir «la contraseña actual» (cambiar clave o email) tiene tope de intentos.
- Pedidos de visitantes y clientes: 12 por red y por hora; el equipo con sesión sin tope.
- Carritos nuevos: 30 por red y por hora.

### Panel y equipo
- Panel con dirección que rota cada hora y 404 para quien no tiene sesión.
- Llaves de acceso y aparatos de confianza exigen haber ingresado hace menos de 15 minutos.
- Baja de una persona, clave restablecida o código reiniciado borran también sus llaves y avisos en el aparato (`revocarAccesosPanel`).
- Cookie del panel `SameSite=Lax` (con `Strict` el panel daba 404 a quien abría un enlace desde otra app).

### Servidor y red
- La dirección de red sale de un solo lugar (`ipDelCliente`), nunca de una cabecera leída a mano. Las redes locales o desconocidas no se limitan (si no, todos los visitantes comparten una bolsa).
- Rutas públicas baratas con tope por red en memoria (429). Páginas caras (búsqueda del listado, imagen para compartir) con tope aparte en el proxy.
- El servidor solo llama a hosts de lista blanca (avisos en el aparato: Google, Mozilla, Apple, Windows).
- Un error con `code` (base o red) nunca se muestra tal cual.
- Cabeceras por dirección: `Cross-Origin-Resource-Policy` en la API y el panel, `no-referrer` en el enlace de activación. CSP con nonce y bots de entrenamiento de IA con 403 (nunca a buscadores).

### Visibilidad y limpieza
- **Alertas de seguridad:** cuando salta un tope que solo se alcanza con un abuso, el administrador recibe campanita y aviso en el aparato, una vez por tipo cada 24 horas, con frases fijas (sin red, documento ni nombre) y sin romper la acción (`alertarSeguridad`).
- **Limpieza diaria** en el cron de la papelera: carritos sin uso (60 días), sesiones vencidas, intentos (2 días), enlaces de activación viejos (30) y auditoría del panel (2 años). Toda tabla que crece sola se suma ahí.
- **Cada cron deja una línea en el registro** con su nombre y solo números, para poder confirmar desde afuera que corrió.

### Compatibilidad con el sitio anterior
- Las direcciones viejas (`/producto/<número>`, `/productos/<categoría>`, registro, recuperar contraseña) llevan a la página de hoy con redirección permanente. Un producto oculto, sin precio o en la papelera no se muestra.

## 3. Lo que se verificó

| Qué | Cómo | Resultado |
|---|---|---|
| Vulnerabilidades de las librerías | `npm audit --omit=dev` | 0 |
| Versiones | `npm outdated` + registro oficial antes de actualizar | Next 16.5.3, sanitize-html 2.19.0, WebAuthn 14.2.1 |
| Consultas por página | registro de sentencias de Postgres | portada 10, ficha 10, búsqueda 5 a 6; ninguna con consulta por cada fila |
| Capacidad | carga local con 2.039 productos, 4 núcleos, una instancia | 66 a 86 páginas por segundo, 0 errores; el límite es el procesador, no la base |
| Uso esperado | 100 usuarios por hora ≈ 0,3 páginas por segundo | sobra más de 200 veces |
| Reglas nuevas con SQL | tests contra Postgres real local, con **dos sucursales** cuando depende de ellas | 18 tests de base y unitarios nuevos |
| Pantallas | tests de pantalla a 320 a 1440 px | sin scroll horizontal ni textos pisados |
| Batería completa | tipos, lint, build y todas las pruebas | 2.015 pasan, 0 fallas |
| Secretos y datos personales | búsqueda de patrones en lo nuevo | limpio |
| Producción | versión, despliegue READY, errores de ejecución, pooler en el registro | bien |
| Secretos en Vercel | solo nombres y tipo, nunca valores | 21 variables de la base también en «Preview» (pendiente) |

## 4. Lo que NO se pudo verificar (pasa en cualquier proyecto parecido)
- El firewall de Vercel, los planes y la facturación, y las copias de seguridad de la base y de las fotos.
- La verificación en dos pasos de las cuentas del dueño (Vercel, GitHub, Cloudflare, base, dominio).
- Cabeceras y velocidad real en producción mientras estuvo el mantenimiento prendido (todo da 503).
- Capacidad en Vercel de verdad: se midió en local.

## 5. Checklist para un proyecto nuevo
1. La variable de la base solo en producción y el código que la rechaza en vistas previas.
2. Una sola función para la dirección de red y una sola para el tope en memoria.
3. Cada ruta pública: tope por red; cada escritura en la base: tope exacto en la base.
4. Mismo mensaje y mismo tiempo exista o no la cuenta (ingreso, recuperar, registro).
5. Cuentas importadas sin contraseña: nunca con plata ni precios especiales en juego.
6. Topes por día de toda la tienda, no solo por red (las redes se alquilan).
7. Cada tope de abuso avisa al administrador, una vez por día por tipo.
8. Cada tabla que crece sola, con su limpieza en el cron diario.
9. Cada cron deja una línea con su nombre y números.
10. Llamadas salientes del servidor solo a una lista blanca.
11. Todo acceso duradero (llave, aparato de confianza) pide ingreso reciente; una baja lo revoca todo.
12. Tests contra Postgres real con dos sucursales; cada falla se vuelve test.
13. Medir antes de afirmar: consultas por página y carga con datos de volumen realista.
14. Verificar el despliegue: versión, estado READY, errores, y una línea de registro propia.
15. Decirle al dueño qué no se pudo revisar y qué le toca a él.

## 6. Lo que sigue pendiente en ELCLON (necesita al dueño)
Filtro de ratas (cambia la política de privacidad y suma un identificador en el navegador), estadísticas de visitas, servidor de mail, copias de seguridad con restauración de prueba, verificación en dos pasos de sus cuentas, sacar de «Preview» las variables de la base y borrar las variables viejas.
