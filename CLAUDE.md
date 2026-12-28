# Página de Arvox Labs — instrucciones para Claude Code

Sitio estático de `arvoxlabs.com.ar` (Arvox Turnos y Arvox Gym), sin dependencias ni compilación: qué hay en cada archivo, en `README.md`. Manual de marca en `marca/index.html` (`arvoxlabs.com.ar/marca`). Dos desarrolladores: Santiago (decide, revisa los pull requests que cambian el contenido y publica) y su hermano Luciano, que se encarga de la parte visual. Respondé en español; los nombres de clases y los comentarios del código, en inglés.

## Reglas

- **Cada push a `main` se publica en `arvoxlabs.com.ar`.** Los cambios se hacen en una rama (`git switch -c nombre-del-cambio`) y entran a `main` con un pull request; nadie commitea directo en `main`. Quién lo mergea (decidido el 28/12/2026): si el cambio es solo visual (estilos, diseño, imágenes, acomodar lo que ya está), lo puede mergear Luciano sin esperar a Santiago. Si cambia lo que dice la página (textos nuevos, precios, lo que se promete, datos de contacto o legales), lo revisa y lo mergea Santiago. Ante la duda, lo revisa Santiago.
- Cada desarrollador hace el push de su propia rama. Claude prepara y commitea en la rama; no hace push salvo que se lo pidan.
- Antes de cambiar algo visual: capturas en tamaño de celular (y de computadora si cambia el diseño), para que Santiago elija. Van también en el PR.
- Marca y tono según el manual (`marca/index.html`). El tono está resumido en «Tono de los textos», más abajo. Nada sobre un cliente (nombre, logo, frase) sin su permiso.
- Commits chicos y descriptivos, en español.

## Tono de los textos: charla directa

Todos los textos que lee la gente se escriben como le explicarías la app a un cliente en persona. Eso incluye pantallas, botones, avisos, mensajes de WhatsApp, guías, la web, posts y videos. Se decidió el 20/12/2026 y el detalle está en el manual de marca (`arvoxlabs-web/marca/index.html`, sección «Tono»).

- Frases completas y con verbo. Una idea por frase.
- No cortes la frase con una coma para pegarle un «en…», «con…», «desde…» o «sin…». Uní las partes con «y», «que» o «para», o partí la frase en dos.
  - No: «Tu página, con tu estilo». Sí: «Tu página con tu logo y tus colores».
  - No: «Lo hacés una sola vez, en unos 10 minutos». Sí: «Lo hacés una sola vez y te lleva unos 10 minutos».
  - No: «Se anula con motivo, y queda quién y cuándo». Sí: «Para anular un cobro tenés que poner el motivo. Queda guardado quién lo anuló y cuándo».
- Los títulos y los botones también tienen que sonar a algo que alguien diría. Por ejemplo «Todo tu gimnasio en una sola app» y no «El gimnasio entero, en una sola app».
- Antes de dar un texto por terminado, leelo en voz alta. Si suena a folleto o a telegrama, reescribilo.
- Sigue valiendo lo de antes: voseo, palabras de todos los días, nada de tecnicismos y prometer solo lo que el producto hace hoy.
- Lo mismo vale para las respuestas de Claude en el chat.

## Ver la página en la computadora

Abrir `index.html` en el navegador (Mac: `open index.html`; Windows: doble clic).
