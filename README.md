# Portafolio de Marcelo Pino Valverde

Ingeniero en Informática full stack, especializado en Ciencia de Datos.

Sitio publicado: https://marcelo-pino-valverde.pages.dev/ (versión en inglés: https://marcelo-pino-valverde.pages.dev/?lang=en)

El portafolio es un recorrido con zoom infinito por seis pasillos. Cada pasillo presenta un proyecto: GesTock, SAGRANK, un campus virtual sobre Moodle, el CRM de la Cámara Chilena de Inteligencia Artificial, Sobre mí y Contacto. Al entrar a un proyecto se abre su ficha y sus capturas se despliegan en una galería curva.

## Cómo está hecho

- Un solo `index.html` con HTML, CSS y JavaScript sin dependencias ni paso de compilación.
- El zoom infinito se dibuja en Canvas 2D. Cada foto interior aparece por desvanecimiento según cuánto de la pantalla cubre, de modo que el recorrido se ve igual en escritorio y en móvil.
- Viñetas ancladas a la foto con líneas curvas en SVG, menú con píldora deslizante, galería curva en 3D con CSS, visor de capturas, odómetro para las cifras y vista resumen en una sola página.
- Español e inglés con selector de idioma; la elección se guarda en el navegador.
- Respeta `prefers-reduced-motion`, funciona con teclado y muestra las fichas aunque JavaScript esté desactivado.
- Datos estructurados `Person` y `FAQPage`, Open Graph, `hreflang`, `robots.txt`, `sitemap.xml` y `llms.txt`.
- Cabeceras de seguridad en `_headers` (HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy y Permissions-Policy).

## Estructura

```
index.html     página completa
img/           fotos de los pasillos, capturas de los proyectos, diagrama del CRM y portada para compartir
_headers       cabeceras HTTP de Cloudflare Pages
robots.txt     permisos para buscadores y rastreadores de IA
sitemap.xml    mapa del sitio
llms.txt       resumen del perfil para modelos de lenguaje
404.html       página para direcciones inexistentes
```

## Publicación

El sitio está en Cloudflare Pages. Para publicar una versión nueva basta subir el contenido de esta carpeta como carga directa, o con Wrangler:

```
npx wrangler pages deploy . --project-name marcelo-pino-valverde
```

Para verlo en local se puede abrir `index.html` directamente en el navegador.

## Créditos

- Tipografías Big Shoulders Display y Archivo, de Google Fonts (licencia SIL Open Font License).
- Fotos de los pasillos generadas con FLUX.1 schnell, Stable Diffusion XL (free.ai) y Seedream 3.5 (Raphael AI).
- Las capturas de GesTock y del campus usan datos de demostración ficticios.

## Contacto

- Correo: marcelopinov.23@gmail.com
- LinkedIn: https://www.linkedin.com/in/marcelo-pino-valverde-670b08182/
