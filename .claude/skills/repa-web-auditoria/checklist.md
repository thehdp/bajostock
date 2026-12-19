# Checklist de auditoría (referencia de `repa-web-auditoria`)

Marcar cada punto como ✓ (bien), ✗ (falla, con evidencia) o ? (no se pudo comprobar).

## 1. Rastreo e indexación
- [ ] `site:dominio` muestra las páginas importantes.
- [ ] Search Console configurado, sitemap enviado y sin errores de cobertura importantes.
- [ ] `robots.txt` no bloquea contenido importante ni a los bots de IA (entrenamiento, búsqueda en vivo y a pedido del usuario).
- [ ] Los bots de IA y buscadores reciben 200, no 403 (firewall, protección contra bots, filtro de ratas).
- [ ] Sin `noindex` en páginas que se quieren posicionar; con `noindex` el panel, la API, las de "gracias" y las privadas.
- [ ] `sitemap.xml` al día: solo URLs con 200 e indexables.
- [ ] Canonical correcto (`https://www.`) en cada página.
- [ ] Redirecciones 301 bien hechas, sin cadenas; sin enlaces internos a 404 o 301.
- [ ] Sin parámetros en URL que generen duplicados.
- [ ] El contenido importante está en el HTML del servidor (se ve sin JavaScript).
- [ ] HTTPS en todo el sitio; el dominio sin `www` y `*.vercel.app` redirigen a `www`.

## 2. Estructura y arquitectura
- [ ] Cada servicio, producto o categoría tiene su propia página y URL descriptiva.
- [ ] No hay dos páginas peleando por la misma búsqueda (canibalización).
- [ ] Enlazado interno: artículos y guías enlazan a las páginas que venden, con texto descriptivo.
- [ ] Migas de pan y menú claros; toda página importante a pocos clics de la portada.
- [ ] Paginación correcta en listados largos.

## 3. Contenido y on-page
- [ ] Un H1 por página que describe lo que se ofrece; H2/H3 ordenados y con sentido.
- [ ] Título único por página (qué + dónde + por qué vos), ~50–60 caracteres.
- [ ] Descripción única, ~140–155 caracteres, con un dato concreto.
- [ ] Respuesta directa al principio; bloques que se entienden solos.
- [ ] Datos concretos y reales (precios, tiempos, garantías); nada genérico ni inventado.
- [ ] Experiencia propia: fotos de trabajos, casos, opinión del negocio.
- [ ] Preguntas frecuentes reales.
- [ ] Autor con nombre y página de autor; fecha de publicación y actualización.
- [ ] Sin repetición forzada de palabras clave; contenido actualizado.
- [ ] Imágenes con `alt` descriptivo y nombre de archivo con sentido.

## 4. Datos estructurados
- [ ] `Organization` o `LocalBusiness` con `sameAs`.
- [ ] `Product` (precio, moneda, disponibilidad), `Service`, `Article`, `FAQPage`, `BreadcrumbList` donde corresponda.
- [ ] Sin campos vacíos ni datos que no coinciden con la página; validado sin errores.

## 5. Autoridad, marca y confianza
- [ ] Datos del negocio visibles: nombre, dirección, teléfono, horarios, iguales en todos lados.
- [ ] Reseñas y valoraciones visibles; Google Business Profile completo (negocio local).
- [ ] Página "quiénes somos" con fotos reales del equipo y el local.
- [ ] Avisos legales, privacidad y contacto.
- [ ] Menciones de la marca en otros sitios (reseñas, directorios del rubro, notas).
- [ ] Perfil de enlaces entrantes natural, sin enlaces rotos hacia el sitio.

## 6. Velocidad
- [ ] Core Web Vitals en verde en celular (LCP, INP, CLS).
- [ ] Imágenes en WebP y livianas; la principal con prioridad, el resto diferidas, con espacio reservado.
- [ ] Videos con miniatura y carga al tocar.
- [ ] Sin scripts de terceros innecesarios; caché bien configurada.

## 7. Celular y experiencia
- [ ] Sin scroll horizontal ni nada cortado (320, 390, 430, 768, 1024, 1440 px y celular acostado).
- [ ] Botones de al menos 44 px; letra de campos ≥ 16 px.
- [ ] Acción principal visible y al alcance del pulgar; botón de compra accesible desde cualquier parte de la ficha.
- [ ] Menú del celular que abre y cierra bien (también con Escape).
- [ ] Imágenes que cargan (sin imágenes rotas).

## 8. Conversión
- [ ] Prueba de los 5 segundos: qué es, para quién, qué hacer.
- [ ] Una acción principal clara, con el mismo verbo en toda la página.
- [ ] Contacto sin fricción (WhatsApp en pestaña nueva, formulario corto).
- [ ] Formularios: etiquetas que no desaparecen, validación, mensaje de resultado, consentimiento aparte, anti-spam; nunca simulan un envío.
- [ ] Checkout sin enlaces que distraen; precios claros.
- [ ] Señales de confianza cerca de la acción (reseñas, garantía, medios de pago).

## 9. Accesibilidad básica
- [ ] Contraste suficiente (WCAG AA); textos de al menos 11 px.
- [ ] Navegación con teclado y foco visible.
- [ ] Botones de solo ícono con `aria-label`; estados que no dependen solo del color.
- [ ] Respeta "reducir movimiento" del sistema.

## 10. IA y agentes
- [ ] La marca aparece cuando se le pregunta a una IA por el servicio en la ciudad.
- [ ] El dominio figura en Common Crawl.
- [ ] Acciones principales preparadas para WebMCP (cuando aplique).
- [ ] Vista previa al compartir (Open Graph y Twitter Card) completa.

## 11. Seguridad visible
- [ ] Cabeceras de seguridad presentes; panel no indexado ni enlazado.
- [ ] Filtro de ratas activo y sin bloquear buscadores ni bots de IA.
