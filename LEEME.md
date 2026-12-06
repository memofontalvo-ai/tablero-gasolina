# Mi Tablero de Gasolina (app instalable)

Esta carpeta es la app completa. Hay que subirla a un hosting con https para poder instalarla en el teléfono. Los datos de cada persona quedan solo en su teléfono.

## Subirla a GitHub Pages

1. En GitHub crea un repositorio nuevo, por ejemplo `tablero-gasolina`, o usa uno que ya tengas.
2. Sube todos los archivos de esta carpeta (`index.html`, `manifest.webmanifest`, `sw.js` y los tres íconos `.png`). Si usas un repositorio que ya tienes, ponlos dentro de una carpeta, por ejemplo `tablero-gasolina/`.
3. En el repositorio entra a Settings, luego Pages. En «Branch» elige `main` y la carpeta `/ (root)`. Guarda.
4. Espera uno o dos minutos. GitHub te muestra la dirección, algo como `https://tu-usuario.github.io/tablero-gasolina/`.

## Instalarla en el teléfono

- iPhone: abre la dirección en Safari, toca Compartir y luego «Añadir a pantalla de inicio».
- Android: abre la dirección en Chrome y toca «Instalar app» o «Añadir a pantalla de inicio».

La primera vez que lea una foto necesita internet, porque descarga el lector de texto. Después queda guardado.

## Actualizar la app

Si cambias `index.html`, cambia también el número de `VERSION` dentro de `sw.js` (por ejemplo `v2`), para que los teléfonos se actualicen.
