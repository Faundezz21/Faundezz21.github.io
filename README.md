<p align="center">
  <img src="assets/logo.svg" alt="CF Development logo" width="72" height="72">
</p>

# Portafolio · Cristóbal Faúndez

Portafolio web personal de **Cristóbal Faúndez**, Egresado de Ingeniería de Ejecución en Informática y Desarrollador Full Stack. Publicado en [cfdevelopment.cl](https://cfdevelopment.cl).

## Stack

- **Frontend:** HTML5, CSS3 y JavaScript vanilla (sin frameworks ni build step)
- **Integraciones:** API pública de GitHub con caché en `localStorage`, FormSubmit (formulario de contacto)
- **Hosting y SEO:** Apache (`.htaccess` con HTTPS forzado, compresión DEFLATE, caché por tipo de archivo y JSON-LD)
- **Extras:** soporte bilingüe (ES/EN), modo claro/oscuro, paleta de comandos (`Ctrl+K`) y mini-juego en Canvas

## Desarrollo local

Abre `index.html` mediante un servidor local (por ejemplo Laragon, Live Server o `npx serve .`) para que funcionen las rutas relativas y la caché de `localStorage`.

## Despliegue

Sube los archivos de la raíz y `assets/` al directorio público del servidor Apache (`public_html` en HostGator). El archivo `.htaccess` bloquea el acceso público a `README.md` y `.git*`.
