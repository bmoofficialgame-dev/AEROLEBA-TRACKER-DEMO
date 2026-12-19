# AEROLEBA · Tracker de vuelo

Aplicación web de la escuela **AEROLEBA** para seguir el vuelo en directo con el GPS del móvil o la tablet.

- **`index.html`**: toda la aplicación en un solo archivo (funciona también abierta directamente desde el ordenador).
- **`manifest.webmanifest`, `sw.js`, `apple-touch-icon.png`, `icons/`**: permiten *instalar* la app y abrirla sin conexión cuando se sirve desde una web (GitHub Pages).

```
aeroleba-tracker/
├── index.html              ← la app
├── manifest.webmanifest    ← datos para instalarla (nombre, colores, iconos)
├── sw.js                   ← service worker (uso sin conexión)
├── apple-touch-icon.png    ← icono para iPhone / iPad
├── icons/                  ← iconos 192 y 512 px
├── .nojekyll               ← GitHub Pages sirve los archivos tal cual
└── .gitignore
```

## Servidor

El Tracker usa **el mismo servidor de perfiles** que el planificador (el Apps Script del repositorio `aeroleba-vuelo`). No hace falta instalar nada más: en la pantalla de inicio de sesión pega la misma dirección `/exec`.

## Publicar con GitHub Pages

1. Crea un repositorio nuevo en GitHub llamado `aeroleba-tracker`, **en la misma cuenta** que `aeroleba-vuelo`.
   > Así las dos apps quedan en el mismo dominio (`https://<tu-usuario>.github.io/`) y comparten la sesión iniciada, la dirección del servidor, el vuelo preparado en el planificador y la caché de espacios aéreos.
   > En una cuenta gratuita, GitHub Pages solo funciona con repositorios **públicos**. El código no contiene contraseñas ni datos de pilotos.
2. Sube todos los archivos de esta carpeta (**Add file → Upload files**, o con git; ver abajo).
3. **Settings → Pages → Deploy from a branch**, rama **main**, carpeta **/ (root)**, **Save**.
4. La app estará en `https://<tu-usuario>.github.io/aeroleba-tracker/`.

Con git desde la terminal:

```bash
cd aeroleba-tracker
git init -b main
git add .
git commit -m "Primera versión de AEROLEBA Tracker"
git remote add origin https://github.com/<tu-usuario>/aeroleba-tracker.git
git push -u origin main
```

## Publicar una versión nueva

1. Sustituye `index.html` por el nuevo (mantén el nombre `index.html`).
2. **Vuelve a añadir** estas líneas justo debajo de `<title>…</title>` (son las que activan la instalación; el `index.html` de este repositorio ya las lleva):

   ```html
   <script>/* App instalable (PWA): solo cuando se sirve desde una web (https) */
   (function(){if(!/^https?:$/.test(location.protocol))return;var l=document.createElement('link');l.rel='manifest';l.href='manifest.webmanifest';document.head.appendChild(l);var a=document.createElement('link');a.rel='apple-touch-icon';a.href='apple-touch-icon.png';document.head.appendChild(a);if('serviceWorker' in navigator)addEventListener('load',function(){navigator.serviceWorker.register('sw.js').catch(function(){})});})();</script>
   ```
3. En `sw.js`, cambia `const VERSION = PREFIJO + 'v1';` por `'v2'`, `'v3'`…
4. Sube los cambios.

## Notas

- El GPS del navegador solo funciona en páginas **https**: GitHub Pages lo es, así que no hay que hacer nada.
- Para que la pantalla no se apague durante el vuelo la app usa *Wake Lock*, también disponible en https.
- La app intenta usar `wx.php` como respaldo para los espacios aéreos de ENAIRE. GitHub Pages no ejecuta PHP, así que ese respaldo no estará disponible; la descarga directa de ENAIRE y la copia guardada siguen funcionando.
- No subas nunca registros de vuelo, trazas (`.gpx`, `.kml`) ni PDF de pilotos: el `.gitignore` ya los bloquea.
