# Control de piñatas

App web instalable (PWA) para registrar los materiales de cada piñata y conocer su costo.
Funciona sin internet y guarda los datos en el propio teléfono.

## Dónde vive cada cosa
Todo el proyecto está en su propia carpeta dentro de `C:\Users\dell\Proyectos\control-pinatas\`:
- `app/`: el código de la app y el repositorio Git (lo que se publica).
- `entregables/`: zips y archivos listos para entregar.
- `respaldos/`: copias de respaldo (por ejemplo los `pinatas-AAAA-MM-DD.json` que guarda la app).

`entregables/` y `respaldos/` están en el `.gitignore`: no se suben a internet.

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
