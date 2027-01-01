# Landing BOOST para academias

Sitio estático (`public/`) servido con Caddy en Railway. Cada push a `main` publica la página.

## Sumar fotos de graduación

1. Guarda la foto en `public/img/` como `graduacion-4.webp`, `graduacion-5.webp`, etc. (horizontal, proporción 3:2, unos 960 px de ancho).
2. En `public/index.html`, sección `id="graduaciones"`, copia una línea `<li>` de la lista `fotos` y cambia el archivo y el texto `alt`.

Con más de tres fotos la tira se desliza hacia los lados.
