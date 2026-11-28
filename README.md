# Página de descarga (GitHub Pages)

Página estática para descargar el APK de **El poder de la alabanza y adoración**.
Es un solo `index.html` sin dependencias externas.

## Publicarla

1. Crea un repositorio público en GitHub (por ejemplo `alabanza-app-descarga`).
2. Sube el contenido de esta carpeta (`index.html`, `assets/`, este README).
3. En el repositorio: **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** / carpeta **/ (root)** → **Save**
4. En unos minutos la página queda en `https://jhoalvi25.github.io/alabanza_y_adoracion/`.

## Subir el APK (GitHub Releases)

GitHub no permite archivos de más de 100 MB dentro del repositorio, por eso el APK va en
**Releases** (hasta 2 GB por archivo):

1. En el repositorio: **Releases → Draft a new release**.
2. Tag: `v1.0.0` · Título: `Versión 1.0.0`.
3. Arrastra el APK y **renómbralo exactamente** `alabanza-y-adoracion.apk`.
4. **Publish release**.

Los botones usan `releases/latest/download/alabanza-y-adoracion.apk`, así que siempre
descargan la versión más reciente. Para actualizar, crea un release nuevo con el mismo
nombre de archivo; no hay que tocar la página.

## Configurar los enlaces

En `index.html` reemplaza `USUARIO` y `REPO` (3 lugares):

- Los 2 botones de descarga (busca `releases/latest/download`).
- La imagen para compartir por WhatsApp (`og:image`).
