---
name: repa-web-cobros
description: "Cobros con Mercado Pago y PayPal en las webs de Alberto: API vigente, tarjeta Cobros en el panel, probador de conexión, webhooks completos y pruebas. Usar al crear, cambiar o revisar cualquier cosa de pagos."
---
<!-- GENERADO POR MasterRepos (reglas/skills/web/repa-web-cobros). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Cobros (Mercado Pago y PayPal)

- Se usa la API vigente de cada uno, a través de su librería oficial actual o con llamadas directas a esa API; nunca una librería o API marcada como obsoleta. En cada sesión se revisa contra la documentación oficial (ver "Versiones al día").
- El panel tiene una tarjeta "Cobros" por cada medio de pago, con semáforo:
  - verde: credenciales cargadas, la prueba de conexión anda (sin cobrar) y llegó un aviso de pago (webhook) hace poco;
  - amarillo: librería o API desactualizada o con fecha de baja anunciada, credenciales por vencer, o hace mucho que no llega un aviso;
  - rojo: credenciales inválidas, prueba de conexión fallida, firmas de webhook inválidas o errores de la API en los últimos cobros.
- Cada aviso dice qué pasa y qué hacer ("Mercado Pago: la librería instalada dejó de recibir soporte, hay que actualizarla antes de …").
- Errores de la API del proveedor (por ejemplo, "versión no soportada" o rechazos inesperados) quedan registrados con el código exacto (sin datos de la tarjeta ni de la persona) y se muestran en esa tarjeta: así un cambio del proveedor se nota antes de perder ventas.
- La URL del webhook usa el dominio `www` y el panel la muestra para copiarla. Si cambia el dominio, el panel avisa que hay que actualizarla en Mercado Pago o PayPal.
- Después de actualizar algo de cobros: tests con el proveedor simulado + una compra real de monto bajo (o con cupón casi total) de punta a punta, que hago yo con tus pasos.
- Las credenciales se cargan y se cambian desde el panel (guardadas cifradas; el panel muestra solo los últimos 4 caracteres). La variable de entorno queda solo como alternativa de arranque.

### Probador de conexión (obligatorio, en el panel)
- Un botón **"Probar conexión"** por cada medio de pago, que nunca cobra y nunca muestra secretos. Muestra cada control con ✓ o ✗ y una explicación:
  1. Credenciales válidas, de qué cuenta son y si son de prueba (sandbox) o de producción. Avisa si estás en producción con credenciales de prueba, o al revés.
  2. Se puede crear un cobro: crea una orden o preferencia de prueba y no la completa.
  3. Webhook: la dirección correcta (con `www`) y la clave de firma cargada. En PayPal, además, que el webhook esté registrado en la cuenta con los eventos que usamos.
  4. Último aviso recibido: cuándo llegó, si la firma fue válida y cuántos avisos con firma inválida hubo.
- Un link **"Abrir checkout de prueba"** que solo abre el sitio del proveedor, para hacer una compra de prueba en sandbox.
- Límite de pruebas por IP (ej.: 12 cada 10 minutos).

### Webhooks completos (la conexión de punta a punta)
- El webhook se verifica con la firma del proveedor, y el pago se confirma consultando la API (monto, moneda y referencia), nunca por lo que diga el aviso solo.
- Procesamiento idempotente: el mismo aviso dos veces no duplica nada. Responde rápido (2xx) y lo pesado se hace después, para que el proveedor no reintente de más.
- El webhook nunca queda bloqueado: ni por el filtro de ratas, ni por el modo mantenimiento, ni por la protección de Vercel.
- Si un aviso no llega, el pago no se pierde: al volver del checkout se consulta el estado a la API, y una revisión periódica (cron barato con secreto) reconcilia los pagos que quedaron "pendientes".
- En Mercado Pago, cada cobro lleva su `notification_url` con el dominio `www`, para no depender de la configuración de la cuenta.
- El panel muestra cada aviso recibido (fecha, tipo, estado, firma válida, pedido asociado), sin datos de la tarjeta ni de la persona.
- Se prueba con el simulador de avisos de cada proveedor (Mercado Pago "Simular notificación", PayPal Webhooks Simulator) y con tests del proveedor simulado: aviso válido, firma inválida, aviso repetido y aviso que no llega.
