# Página de Arvox Labs — instrucciones para Claude Code

Sitio estático de `arvoxlabs.com.ar` (Arvox Turnos y Arvox Gym), sin dependencias ni compilación: qué hay en cada archivo, en `README.md`. Manual de marca en `marca/index.html` (`arvoxlabs.com.ar/marca`). Dos desarrolladores: Santiago (decide, revisa los pull requests y publica) y su hermano Luciano. Respondé en español; los nombres de clases y los comentarios del código, en inglés.

## Reglas

- **Cada push a `main` se publica en `arvoxlabs.com.ar`.** Los cambios se hacen en una rama (`git switch -c nombre-del-cambio`) y entran a `main` con un pull request que revisa Santiago; nadie commitea directo en `main`. El merge lo hace Santiago.
- Cada desarrollador hace el push de su propia rama. Claude prepara y commitea en la rama; no hace push salvo que se lo pidan.
- Antes de cambiar algo visual: capturas en tamaño de celular (y de computadora si cambia el diseño), para que Santiago elija. Van también en el PR.
- Marca y tono según el manual (`marca/index.html` y `arvox-labs/CLAUDE.md`): voseo, frases cortas, sin tecnicismos; prometer solo lo que el producto hace hoy. Nada sobre un cliente (nombre, logo, frase) sin su permiso.
- Commits chicos y descriptivos, en español.

## Ver la página en la computadora

Abrir `index.html` en el navegador (Mac: `open index.html`; Windows: doble clic).
