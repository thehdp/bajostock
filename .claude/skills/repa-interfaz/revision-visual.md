# Chequeo automático de botones (se pega en la consola o se corre con Playwright)

Marca los botones **demasiado redondos** (radio mayor a 8 px), los **pegados** (menos de 8 px de separación) y los **chicos al toque** (menos de 44 px de alto en pantallas táctiles). Se corre en cada ancho (320, 390, 430, 768, 1024 y 1440) y en cada pantalla principal. **Cualquier cosa que devuelva es un error a corregir**; cada falla se vuelve un test del proyecto.

```js
(() => {
  const mal = [];
  const sel = 'button, a.btn, [role="button"], input[type="button"], input[type="submit"]';
  const botones = [...document.querySelectorAll(sel)].filter((b) => b.offsetParent && !b.closest('[data-sin-revisar]'));
  const nombre = (b) => (b.textContent || b.getAttribute('aria-label') || b.value || '').trim().slice(0, 30);
  const tactil = matchMedia('(pointer: coarse)').matches;
  const rects = botones.map((b) => b.getBoundingClientRect());
  botones.forEach((b, i) => {
    const radio = parseFloat(getComputedStyle(b).borderTopLeftRadius) || 0;
    if (radio > 8 && !b.hasAttribute('data-redondo')) mal.push({ falla: 'demasiado redondo', boton: nombre(b), radio });
    if (tactil && rects[i].height < 44) mal.push({ falla: 'muy chico para tocar', boton: nombre(b), alto: Math.round(rects[i].height) });
  });
  for (let i = 0; i < botones.length; i++) for (let j = i + 1; j < botones.length; j++) {
    if (botones[i].contains(botones[j]) || botones[j].contains(botones[i])) continue;
    const a = rects[i], b = rects[j];
    const soloV = Math.min(a.bottom, b.bottom) - Math.max(a.top, b.top);      // se pisan en vertical → misma fila
    const soloH = Math.min(a.right, b.right) - Math.max(a.left, b.left);      // se pisan en horizontal → misma columna
    const gapH = soloV > 0 ? Math.max(a.left - b.right, b.left - a.right) : null;
    const gapV = soloH > 0 ? Math.max(a.top - b.bottom, b.top - a.bottom) : null;
    if ((gapH !== null && gapH < 8) || (gapV !== null && gapV < 8)) mal.push({ falla: 'botones pegados', entre: [nombre(botones[i]), nombre(botones[j])], separacion: Math.round(gapH ?? gapV) });
  }
  return mal;
})();
```

Excepciones (se marcan en el HTML, no se ignoran en el chequeo): `data-redondo` en un botón de solo ícono que **tiene que** ser circular (por ejemplo el avatar), y `data-sin-revisar` en una zona que no es nuestra (un widget de terceros). Las pastillas de estado (etiquetas que no se tocan) no son botones y no entran.
