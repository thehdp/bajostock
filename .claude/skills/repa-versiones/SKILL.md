---
name: repa-versiones
description: "Revisión de versiones al empezar cada sesión de trabajo: Node.js, Python, .NET, dependencias, Tesseract, Playwright, age, Postgres, GitHub Actions y las APIs de Mercado Pago y PayPal. Usar al comenzar a trabajar en un proyecto o al actualizar dependencias."
---
<!-- GENERADO POR MasterRepos (reglas/skills/general/repa-versiones). NO EDITAR ACÁ: se pisa en la próxima sincronización. -->

# Versiones al día

- Al arrancar cada sesión de trabajo en un proyecto, revisá que no haya nada viejo y avisame en el chat antes de seguir. Se revisa lo que el proyecto use:
  - **Node.js**: contra el calendario oficial (github.com/nodejs/Release). Avisá si está fuera de soporte o le quedan menos de 3 meses.
  - **Python** y **.NET** (programas de Windows y servidores en Python): versión en soporte.
  - **Dependencias** (`npm outdated` + `npm audit`; `pip list --outdated` + `pip-audit`): vulnerabilidades y versiones nuevas, sobre todo Next.js, React, TypeScript, sharp, pg y las de seguridad (WebAuthn, cifrado).
  - **Tesseract / OCR**: versión de `tesseract.js` y de sus datos de idioma (`spa.traineddata`), que se actualizan juntos.
  - **Playwright** y su navegador, **age** (que soporte claves post-cuánticas) y el **cliente de Postgres** (igual o más nuevo que la base).
  - **Cobros (Mercado Pago y PayPal)**: versión de sus librerías y de la API que usamos, contra la documentación y los avisos oficiales de cada uno (versiones o funciones que dejan de andar, cambios en webhooks y firmas). Si algo está desactualizado o va a dejar de funcionar, avisame primero que nada, con la fecha límite.
  - **GitHub Actions** de los workflows (`actions/checkout`, `setup-node`…) en su versión mayor vigente.
- Qué se hace con lo que aparece:
  - **Vulnerabilidades y parches de seguridad**: se actualizan en el momento, con tests.
  - **Versiones nuevas menores**: se actualizan con tests y te aviso.
  - **Versiones mayores** (Node 22→24, Next 15→16, TypeScript 5→7, Tesseract 5→6): te propongo el cambio, espero tu OK y se prueba antes de producción en una rama o vista previa, porque suelen romper cosas.
- Después de actualizar algo del OCR, se corre de nuevo contra **todas** las muestras reales, no solo la nueva.
- Si una versión nueva rompe algo, se fija la anterior (con versión exacta) y se anota el motivo en el CLAUDE.md del proyecto.
