---
name: repa-web-ratas
description: "Filtro de ratas obligatorio en todas las webs de Alberto: quién queda bloqueado, quién nunca, cómo se reconoce al equipo, la página de la rata y la pestaña del panel. Usar al crear una web, un login o tocar el bloqueo de intentos."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-ratas). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Filtro de ratas

## Filtro de ratas (todas las webs, sin excepción)
- Toda web lleva el filtro de ratas, tenga o no panel.
- **Quién cae** (bloqueo de 24 h del equipo en toda la web):
  - un intento de login fallido con credenciales típicas: `admin`, `123456`, `password`, `root`, contraseña igual al usuario, usuarios por defecto que no existen, patrones numéricos, intentos de inyección;
  - insistir con claves al azar (ej.: 8 fallos en 15 minutos);
  - tocar rutas trampa de escáneres: `wp-login.php`, `wp-admin`, `xmlrpc.php`, `.env`, `.git`, `phpmyadmin`, `cgi-bin`, `actuator`, `.aws`, `administrator`, `boaform`…
- **Quién nunca cae**:
  - mi clave real: el filtro solo se dispara cuando el login falla;
  - un equipo que ya entró bien (queda "a salvo" 90 días) o que tiene sesión abierta;
  - los buscadores y rastreadores de IA;
  - un tipeo común.
- **Cómo reconoce al equipo**, en capas, para no bloquear a inocentes que comparten IP: identificador aleatorio del navegador (cookie + localStorage), huella del equipo y, como último recurso, IP + navegador. Nunca la IP sola.
- **La página de bloqueo**: "¡Hola!" + "En esta academia no recibimos las ratas.", con la rata gigante saludando, animada, sin scripts ni archivos externos. **Nunca dice cuánto dura ni cómo salir**: que piense que es para siempre (el bloqueo real es de 24 h).
- Afuera del bloqueo quedan siempre los webhooks de pago.
- Si la base o Redis fallan, no se bloquea a nadie.
- Se guarda solo la palabra débil probada, nunca la clave completa que tipearon.
- En el panel, una pestaña 🐀 **Ratas** con las atrapadas (motivo, IP, país, equipo, tiempo restante) y los botones "Perdonar" y "Perdonar a todas" (con confirmación).
- Los textos de privacidad declaran el identificador técnico del navegador y la huella.
