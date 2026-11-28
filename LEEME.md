# Control de piñatas

App web instalable (PWA) para registrar los materiales de cada piñata y conocer su costo.
Funciona sin internet y guarda los datos en el propio teléfono.

## Archivos
- `index.html`: toda la app (diseño, lógica y datos)
- `manifest.webmanifest`, `sw.js`, `icon-*.png`: lo que la hace instalable y offline

## Probarla en la laptop
Abre `index.html` en Chrome. (Para probar la instalación hace falta servirla: `python3 -m http.server`.)

## Instalarla en el iPhone
1. Publica la carpeta en un hosting estático gratuito (GitHub Pages o Netlify).
2. Abre la dirección en Safari en el iPhone.
3. Compartir → "Añadir a pantalla de inicio".

## Al cambiar index.html
Sube el número de `VERSION` en `sw.js` para que el teléfono descargue la versión nueva.
