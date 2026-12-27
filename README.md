# arvoxlabs.com.ar

Página de presentación de **Arvox Labs** (Tucumán): Arvox Turnos y Arvox Gym.

Es un sitio estático, sin dependencias ni paso de compilación: se edita `index.html` y se publica. Se sirve con Cloudflare Pages en `arvoxlabs.com.ar`; cada push a `main` se publica solo.

| Archivo | Qué es |
| --- | --- |
| `index.html` | La página completa (estilos incluidos). Fuente: Archivo, de Google Fonts. |
| `favicon.svg` | Ícono de la pestaña (isotipo). |
| `img/logo-horizontal.svg`, `img/logo-vertical.svg`, `img/isotipo.svg` | Logos oficiales con fondo transparente, recortados al dibujo. Originales en `Documents\arvox-labs\logos\SVGs`. |
| `privacidad/index.html` | Privacidad de la página (`arvoxlabs.com.ar/privacidad`): qué pasa con los datos al entrar o al escribirnos, y dónde está la política de cada app. |
| `marca/index.html` | Manual de marca (logo, versiones, colores, tipografía, elementos, tono, archivos). Se ve en `arvoxlabs.com.ar/marca`; no aparece en Google (`noindex`). |
| `img/*-negativo.svg` | Logos en negativo (niebla y gris claro, para fondos oscuros). |
| `img/turnos/app/` | Capturas de Arvox Turnos para la portada, con marco de notebook (`d-*`, 1400 × 875) y de celular (`m-*`, 560 × 1176), del mismo tamaño que las de Arvox Gym (`gym/img/`). Salen de los negocios de ejemplo de `create_demo_data`. |
| `img/og.png` | Imagen de 1200 × 630 que muestran WhatsApp y las redes al compartir el link. |

Colores del logo: carbón `#363636`, «LABS» `#616161`, fondo `#F2F2F2` (negativo: `#F2F2F2` y `#A7A7A7` sobre `#363636`). Cada producto tiene su logo (`img/gym/`, `img/turnos/`: el isotipo con un cuadrado del color del producto) y su color: Arvox Gym naranja `#E8501A` (fondo de su página `#111111`), Arvox Turnos azul `#3D5AFE`. En los negativos y en el ícono de la app (fondo carbón), el color del producto se aclara para llegar a 3,5:1: naranja `#EA5D2B`, azul `#6A80FE`; el nombre va en `#BDBDBD`.

## Ver la página en la computadora

Abrir `index.html` con doble clic en el navegador.

## Probar la vista previa de WhatsApp

Después de publicar, pegar `https://arvoxlabs.com.ar` en el depurador de Facebook (developers.facebook.com/tools/debug) y tocar «Volver a extraer»: WhatsApp usa la misma información.
