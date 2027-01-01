# Landing BOOST para academias

Sitio estático (`public/`) servido con Caddy en Railway. Cada push a `main` publica la página.

## Sumar fotos de graduación

1. Guarda la foto en `public/img/` como `graduacion-7.webp`, `graduacion-8.webp`, etc. (horizontal, proporción 12:7, 1440 x 840 px).
2. En `public/index.html`, sección `id="graduaciones"`, copia una línea `<button>` de la lista `minis`, cambia el archivo, el texto `alt` y el crédito de la academia (`data-credito`), y deja `aria-pressed="false"`.

Con más de seis fotos, las miniaturas se deslizan.
