# Portafolio GIS · Josue Chiara

Sitio estático personal, preparado para GitHub Pages.

## Estructura

- index.html: contenido, estilos e interacciones del portafolio.
- assets/img/: fotografía y muestras cartográficas.
- assets/video/: demostración de QGIS.

## Vista local

Desde esta carpeta, ejecuta py -m http.server 8000 y abre http://localhost:8000.

## Analítica de visitas

El contador está preparado para GoatCounter, pero queda desactivado hasta asignar un código de sitio propio.

1. Crea un sitio en https://www.goatcounter.com/ usando el dominio josuechiara22.github.io.
2. En la configuración del sitio, activa “Allow adding visitor counts on your website”.
3. En index.html, reemplaza el valor vacío de METRICS_SITE_CODE por el código de sitio de GoatCounter (la parte anterior a .goatcounter.com).

No pongas una clave API en el HTML público. El contador empieza desde su activación; no recupera visitas previas. GoatCounter puede tardar hasta cuatro horas en actualizar el contador visible.

## Publicación en GitHub Pages

El contenido del sitio está en la raíz del repositorio. En la configuración de Pages, selecciona la rama main y la carpeta raíz (/) si Pages aún no está configurado.