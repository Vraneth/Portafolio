# Portafolio de Marcelo Pino Valverde

Ingeniero en Informática full stack, especializado en Ciencia de Datos.

Sitio publicado: https://marcelo-pino-valverde.pages.dev/

El sitio tiene tres versiones del mismo portafolio:

- **Portafolio principal** (raíz): una página oscura recorrida por una cinta de luz. Cada proyecto tiene una figura 3D de partículas que se mueve sola, sigue al cursor, se dispersa a su paso y se puede girar arrastrándola. Incluye galerías con las capturas de cada proyecto y un visor a pantalla completa con zoom táctil, forma de trabajo, Sobre mí, cifras, preguntas frecuentes y contacto.
- **Portada anterior** (`/anterior/`): una landing con scroll suave, parallax y figuras de partículas en 3D que se transforman según la sección.
- **Recorrido** (`/recorrido/`): un recorrido con zoom infinito por seis pasillos. Cada pasillo presenta un proyecto: GesTock, SAGRANK, un campus virtual sobre Moodle, el CRM de la Cámara Chilena de Inteligencia Artificial, Sobre mí y Contacto. Al entrar a un proyecto se abre su ficha y sus capturas se despliegan en una galería curva. Con `?vista=resumen` se abre directamente la vista resumen.

## Cómo está hecho

- HTML, CSS y JavaScript sin paso de compilación. El portafolio principal y la portada anterior usan Lenis para el scroll suave (con desplazamiento nativo si no carga); el recorrido no tiene dependencias.
- La cinta de luz y las figuras 3D del portafolio principal se dibujan con WebGL2 y sombreadores propios, solo mientras están en pantalla. Sin WebGL2 queda un degradado fijo y las figuras se ocultan.
- La portada anterior dibuja sus partículas en un solo Canvas 2D con proyección en perspectiva.
- El zoom infinito se dibuja en Canvas 2D. Cada foto interior aparece por desvanecimiento según cuánto de la pantalla cubre, de modo que el recorrido se ve igual en escritorio y en móvil.
- Viñetas ancladas a la foto con líneas curvas en SVG, menú con píldora deslizante, galería curva en 3D con CSS, visor de capturas, odómetro para las cifras y vista resumen en una sola página.
- Inglés y español con selector de idioma en las tres versiones. Abren en inglés por defecto (`?lang=es` para español) y la elección se guarda en el navegador, compartida entre ellas.
- Respeta `prefers-reduced-motion`, funciona con teclado y muestra las fichas aunque JavaScript esté desactivado.
- Datos estructurados `Person` y `FAQPage`, Open Graph, `hreflang`, `robots.txt`, `sitemap.xml` y `llms.txt`.
- Cabeceras de seguridad en `_headers` (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy y Permissions-Policy).

## Estructura

```
index.html     portafolio principal
img/           capturas de los proyectos, diagramas del CRM y portada para compartir
anterior/      portada anterior, con sus propias imágenes
recorrido/     versión recorrido con zoom infinito, con sus propias imágenes
_headers       cabeceras HTTP de Cloudflare Pages
robots.txt     permisos para buscadores y rastreadores de IA
sitemap.xml    mapa del sitio
llms.txt       resumen del perfil para modelos de lenguaje
404.html       página para direcciones inexistentes
```

## Publicación

El sitio está en Cloudflare Pages. Para publicar una versión nueva basta subir el contenido del repositorio como carga directa, o con Wrangler:

```
npx wrangler pages deploy . --project-name marcelo-pino-valverde
```

Para verlo en local conviene servir la carpeta (por ejemplo `python -m http.server`), porque las versiones se enlazan con rutas relativas.

## Créditos

- Tipografías Bricolage Grotesque, Figtree, Fraunces, JetBrains Mono, Big Shoulders Display y Archivo, de Google Fonts (licencia SIL Open Font License).
- Fotos de los pasillos generadas con FLUX.1 schnell, Stable Diffusion XL (free.ai) y Seedream 3.5 (Raphael AI).
- Las capturas de GesTock y del campus usan datos de demostración ficticios.

## Contacto

- Correo: marcelopinov.23@gmail.com
- LinkedIn: https://www.linkedin.com/in/marcelo-pino-valverde-670b08182/
