# SoilField: paquete para publicar

Contenido: index.html (la app), manifest.json y sw.js (instalación y modo sin conexión), icon-192.png e icon-512.png.
Debe servirse por HTTPS (con eso funciona el GPS).

## Opción A: Netlify (la más simple)
1. Entra a https://app.netlify.com/drop
2. Descomprime este zip y arrastra la carpeta completa.
3. Netlify te da un enlace HTTPS. Ábrelo en el teléfono.

## Opción B: GitHub Pages
1. Crea un repositorio y sube estos 5 archivos.
2. En Settings > Pages, elige la rama principal y guarda.
3. Usa el enlace https://TU-USUARIO.github.io/TU-REPO/

## Instalar en el teléfono
Abre el enlace con internet y entra una vez al mapa. Luego usa "Agregar a pantalla de inicio" (Safari en iPhone, menú de Chrome en Android).

## Importante
- Los datos se guardan solo en el navegador de cada dispositivo. Haz "Respaldo completo" al terminar cada jornada.
- Sin conexión, la app y tus registros funcionan, pero el mapa solo muestra zonas que ya viste con internet.
- Si cambias archivos y vuelves a publicar, sube el número V de sw.js (soilfield-v2...) para que los teléfonos se actualicen.
