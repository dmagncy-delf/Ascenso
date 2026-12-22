# ASCENSO · Personal OS

Aplicación web progresiva (PWA) para uso personal. No requiere build ni dependencias.

## Publicar gratis con GitHub Pages

1. Crea un repositorio nuevo llamado `ascenso` en GitHub.
2. Si quieres mantener privado el código, GitHub Pages en repositorios privados depende del plan; con GitHub Free, usa un repositorio público. No incluyas datos personales en el código.
3. Descomprime este paquete y sube **el contenido** de la carpeta (index.html, manifest.webmanifest, sw.js e icons/) a la raíz del repositorio.
4. En el repositorio, entra a **Settings → Pages**.
5. En **Build and deployment**, elige **Deploy from a branch**.
6. Selecciona la rama `main` y carpeta `/(root)`, y pulsa **Save**.
7. Espera a que GitHub Pages publique. La URL será `https://TU-USUARIO.github.io/ascenso/`.

## Instalar en iPhone

1. Abre la URL publicada en Safari (no dentro del navegador de otra app).
2. Toca Compartir.
3. Selecciona **Añadir a pantalla de inicio**.
4. Activa **Abrir como app** si aparece y toca Añadir.

## Datos y privacidad

- Los datos se guardan en localStorage del navegador/dispositivo.
- No hay cuenta, analítica, servidor ni sincronización en la nube.
- Los datos no se comparten con GitHub Pages.
- Usa **Progreso → Exportar respaldo JSON** regularmente. Borrar datos del sitio o cambiar de dispositivo puede perder la información local.
- Esta versión no integra notificaciones push ni sincronización multidispositivo.

## Actualizar la aplicación

Sube los archivos nuevos al repositorio. Si cambias `sw.js`, incrementa el nombre de caché para forzar una actualización, por ejemplo `ascenso-static-v2`.
