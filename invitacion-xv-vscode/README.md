# Invitación XV años de María

Proyecto inicial exportado desde Stitch y preparado como sitio estático para abrir en Visual Studio Code y publicar en GitHub Pages.

## Archivos

- `index.html`: página principal (antes `code.html`).
- `screen.png`: captura de referencia exportada desde Stitch.
- `DESIGN.md`: guía visual y sistema de diseño exportados desde Stitch.

## Abrir en Visual Studio Code

1. Extrae la carpeta del proyecto.
2. En VS Code, selecciona **Archivo > Abrir carpeta...** y elige `invitacion-xv-vscode`.
3. Abre `index.html` para revisar o editar el código.
4. Para una vista previa local, puedes usar la extensión **Live Server** o abrir `index.html` directamente en el navegador.

La página usa Tailwind CSS desde CDN y fuentes de Google Fonts; para ver esos estilos y tipografías se necesita conexión a Internet.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub llamado `invitacion-xv`.
2. Para una cuenta GitHub Free, el repositorio debe ser público para publicar con GitHub Pages.
3. Sube el **contenido** de esta carpeta a la raíz del repositorio (no subas solamente el archivo ZIP).
4. En el repositorio, abre **Settings > Pages**.
5. En **Build and deployment**, elige **Deploy from a branch**.
6. Selecciona la rama `main` y la carpeta `/(root)`, y guarda.
7. Cuando termine el despliegue, GitHub mostrará la dirección pública de la invitación en esa misma sección.

## Pendientes antes de compartir la invitación

Esta es una preparación inicial del HTML exportado, no una versión final funcional:

- El reproductor actual actualiza una interfaz y un contador, pero aún no reproduce un archivo de audio real.
- El formulario de canciones muestra una confirmación visual, pero todavía no envía ni guarda las recomendaciones.
- El botón de ubicación apunta a Google Maps de forma genérica; falta configurar el destino exacto.
- Algunas imágenes del HTML están enlazadas a direcciones externas de Stitch/Googleusercontent; conviene descargarlas o reemplazarlas por archivos locales del proyecto para evitar imágenes rotas.

No publiques datos privados de la familia. Recuerda que el sitio de GitHub Pages será accesible públicamente mediante su enlace.
