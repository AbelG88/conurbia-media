# Página de conurbia.ar

- `public/index.html`: la página (un solo archivo).
- `public/og.png`: imagen para compartir en redes.
- `wrangler.jsonc`: Worker `conurbia-media` con estos archivos como estáticos.

En Cloudflare: Workers y Pages > Importar repositorio > carpeta raíz `web`.
Cada push a `main` publica solo.
