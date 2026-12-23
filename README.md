# Feliz tercer aniversario · Tafa y Gene

Tarjeta web animada de tercer aniversario: una tarjeta que se desliza al entrar, con Tafa (el gatito naranja) y Gene (el gatito blanco) acurrucados entre hojas, flores y corazones.

![Vista previa de la tarjeta](preview.png)

## Contenido del repositorio

| Archivo | Descripción |
| --- | --- |
| `index.html` | Página completa y autocontenida: HTML, CSS, SVG animado y tipografías incrustadas. No usa JavaScript ni recursos externos. |
| `preview.png` | Captura de referencia de la tarjeta terminada. |
| `.nojekyll` | Archivo vacío que indica a GitHub Pages que publique los archivos tal cual, sin procesarlos con Jekyll. |
| `.gitignore` | Evita subir archivos temporales del sistema operativo y del editor. |
| `README.md` | Este documento. |

## Ver la tarjeta localmente

Abre `index.html` en cualquier navegador moderno (doble clic). Funciona sin conexión a internet.

## Publicar en GitHub Pages (manual)

1. Crea un repositorio nuevo en GitHub. Para usar GitHub Pages gratis, el repositorio debe ser público (GitHub Pages en repositorios privados requiere un plan que lo permita).
   - Nombre sugerido: `tafa-y-gene` (puedes usar otro).
   - No hace falta inicializarlo con README ni con `.gitignore`.
2. Sube el contenido de esta carpeta a la raíz del repositorio. Hay dos formas:
   - **Desde la web:** en el repositorio, usa **Add file → Upload files** y arrastra `index.html`, `README.md`, `preview.png` y `.gitignore`. Como los archivos que empiezan con punto a veces quedan ocultos en el explorador de Windows, crea `.nojekyll` con **Add file → Create new file**, escribe `.nojekyll` como nombre, deja el contenido vacío y haz clic en **Commit changes**.
   - **Con Git desde la terminal**, dentro de esta carpeta:

     ```bash
     git init
     git add .
     git commit -m "feat: add third anniversary card"
     git branch -M main
     git remote add origin https://github.com/USUARIO/REPO.git
     git push -u origin main
     ```

     Reemplaza `USUARIO` y `REPO` por tu usuario y el nombre del repositorio. Si Git se queja porque falta tu identidad, configúrala una sola vez con `git config --global user.name "Tu Nombre"` y `git config --global user.email "tu@correo.com"`.
3. En GitHub, entra al repositorio y ve a **Settings → Pages**.
4. En **Build and deployment**, elige **Source: Deploy from a branch**.
5. En **Branch**, selecciona `main` y la carpeta `/(root)`. Haz clic en **Save**.
6. Espera unos minutos (GitHub indica que la primera publicación puede tardar hasta 10 minutos) y visita:
   - `https://USUARIO.github.io/REPO/` si el repositorio tiene un nombre distinto de `USUARIO.github.io`.
   - `https://USUARIO.github.io/` si el repositorio se llama exactamente `USUARIO.github.io`.

`index.html` debe llamarse así, en minúsculas, y estar en la raíz de la rama publicada; es el archivo de entrada que busca GitHub Pages.

## Actualizar la tarjeta

Edita `index.html`, haz commit y push (o sube el archivo de nuevo desde la web). GitHub Pages vuelve a publicar el sitio automáticamente con cada cambio en la rama `main`.

Los textos que se muestran en la tarjeta están directamente en `index.html`: el título, los nombres, la frase y la despedida. Las tipografías (`Great Vibes` y `Cormorant Garamond`) están incrustadas en el propio archivo, por lo que no dependen de Google Fonts ni de otros servicios.

## Notas

- La página no usa JavaScript, cookies, analítica ni recursos externos.
- Respeta la preferencia del sistema `prefers-reduced-motion`: si está activada, muestra la tarjeta quieta y sin animaciones.
- Es un proyecto personal: no se incluye un archivo `LICENSE`, por lo que los derechos quedan reservados por sus autores. Si deseas publicarlo como código abierto, agrega la licencia que prefieras.
