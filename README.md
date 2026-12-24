# Portafolio de Marcelo Pino Valverde

Ingeniero en Informática full stack, especializado en Ciencia de Datos.

Sitio publicado: https://marcelo-pino-valverde.pages.dev/

El sitio tiene dos versiones del mismo portafolio:

- **Portafolio principal** (raíz): una landing oscura con scroll suave, parallax y figuras de partículas en 3D que se transforman según la sección (base de datos, diseño web, código, nube, red). Se pueden girar arrastrándolas. Incluye galerías curvas con las capturas de cada proyecto, Sobre mí, preguntas frecuentes y contacto.
- **Recorrido** (`/recorrido/`): un recorrido con zoom infinito por seis pasillos. Cada pasillo presenta un proyecto: GesTock, SAGRANK, un campus virtual sobre Moodle, el CRM de la Cámara Chilena de Inteligencia Artificial, Sobre mí y Contacto. Al entrar a un proyecto se abre su ficha y sus capturas se despliegan en una galería curva. Con `?vista=resumen` se abre directamente la vista resumen.

## Cómo está hecho

- HTML, CSS y JavaScript sin paso de compilación. La landing usa Lenis para el scroll suave (con desplazamiento nativo si no carga) y dibuja las partículas en un solo Canvas 2D con proyección en perspectiva; el recorrido no tiene dependencias.
- El zoom infinito se dibuja en Canvas 2D. Cada foto interior aparece por desvanecimiento según cuánto de la pantalla cubre, de modo que el recorrido se ve igual en escritorio y en móvil.
- Viñetas ancladas a la foto con líneas curvas en SVG, menú con píldora deslizante, galería curva en 3D con CSS, visor de capturas, odómetro para las cifras y vista resumen en una sola página.
- Inglés y español con selector de idioma en las dos versiones. Abren en inglés por defecto (`?lang=es` para español) y la elección se guarda en el navegador, compartida entre ambas.
- Respeta `prefers-reduced-motion`, funciona con teclado y muestra las fichas aunque JavaScript esté desactivado.
- Datos estructurados `Person` y `FAQPage`, Open Graph, `hreflang`, `robots.txt`, `sitemap.xml` y `llms.txt`.
- Cabeceras de seguridad en `_headers` (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy y Permissions-Policy).

## Estructura

```
index.html     portafolio principal (landing)
img/           capturas de los proyectos, diagramas del CRM y portada para compartir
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

Para verlo en local conviene servir la carpeta (por ejemplo `python -m http.server`), porque el recorrido enlaza a la raíz con rutas relativas.

## Créditos

- Tipografías Big Shoulders Display y Archivo, de Google Fonts (licencia SIL Open Font License).
- Fotos de los pasillos generadas con FLUX.1 schnell, Stable Diffusion XL (free.ai) y Seedream 3.5 (Raphael AI).
- Las capturas de GesTock y del campus usan datos de demostración ficticios.

## Contacto

- Correo: marcelopinov.23@gmail.com
- LinkedIn: https://www.linkedin.com/in/marcelo-pino-valverde-670b08182/
