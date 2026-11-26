# Rutinas de Spinning — App para iPhone

Es una app web instalable (PWA). En el iPhone se agrega a la pantalla de inicio desde Safari.
Abre a pantalla completa, con su propio ícono y sin barra del navegador.
Después de abrirla una vez, funciona sin internet.

## Archivos
- `index.html` — la app
- `manifest.webmanifest` — nombre, ícono y colores de la app
- `sw.js` — guarda la app en el teléfono para usarla offline
- `icons/` — íconos

## Paso 1: subir la carpeta (elige una opción)

El iPhone necesita abrir la app desde una dirección web **https**.
Un archivo abierto directo desde Archivos no se puede instalar.

### Opción A: Netlify Drop (la más rápida, gratis)
1. En la computadora entra a https://app.netlify.com/drop
2. Arrastra la carpeta `spinning-app` completa.
3. Copia la dirección que te da (algo como `https://nombre.netlify.app`).

### Opción B: GitHub Pages (gratis, queda en tu cuenta)
1. Crea un repositorio nuevo, por ejemplo `spinning`.
2. Sube el contenido de la carpeta (index.html en la raíz).
3. Ve a Settings → Pages → Source: rama `main`, carpeta `/root` → Save.
4. Tu app queda en `https://TU-USUARIO.github.io/spinning/`

### Opción C: desde tu PC en la red de casa (sin subir nada)
1. En la carpeta abre una terminal y ejecuta: `python -m http.server 8000`
2. Busca la IP de tu PC con `ipconfig` (ej. 192.168.1.50).
3. En el iPhone, con el mismo Wi-Fi, abre `http://192.168.1.50:8000`
Nota: así se instala, pero **no funciona sin internet** y la PC debe estar prendida.
Para uso offline usa la opción A o B.

## Paso 2: instalar en el iPhone
1. Abre la dirección en **Safari** (no Chrome).
2. Toca el botón **Compartir** (cuadro con flecha hacia arriba).
3. Elige **Agregar a pantalla de inicio** → **Agregar**.
4. Abre la app desde el ícono una vez con internet; desde ahí ya funciona sin conexión.

## Consejos de uso
- Quita el **modo silencio** y sube el volumen para escuchar pitidos y voz.
- La pantalla se mantiene encendida mientras corre la rutina (iOS 16.4 o más reciente).
- Si bloqueas el teléfono, al regresar el temporizador se pone al día solo.

## Actualizar la app
Si cambias algo en `index.html`, sube el archivo de nuevo y cambia en `sw.js`
la línea `const CACHE = 'spinning-v1';` a `spinning-v2` para que el iPhone baje la versión nueva.
