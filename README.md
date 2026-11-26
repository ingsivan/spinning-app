# Rutinas de Spinning

App web instalable (PWA) con cuatro rutinas de spinning y temporizador guiado.
Funciona en **iPhone, Android y PC**. Se instala con su propio ícono, abre en su propia ventana y,
después de abrirla una vez, funciona sin internet.

**Dirección de la app:** https://ingsivan.github.io/spinning-app/

## Rutinas
| Rutina | Duración | Objetivo |
|---|---|---|
| Quema Grasa HIIT | ~36 min | Bajar de peso con sprints e intervalos |
| Piernas de Acero | ~40 min | Fuerza en piernas con subidas a cadencia baja |
| Cardio Constante | 30 min | Principiantes y resistencia aeróbica |
| Tabata Express | 20 min | Alta intensidad en poco tiempo |

Cada bloque indica cadencia (RPM), esfuerzo (1–10) y posición (sentado o de pie).
Suenan pitidos en los últimos 3 segundos y una voz anuncia cada bloque.

## Instalar

### iPhone / iPad
1. Abre la dirección de la app en **Safari** (no en Chrome).
2. Toca **Compartir** (cuadro con flecha hacia arriba).
3. Elige **Agregar a pantalla de inicio** → **Agregar**.
4. Ábrela una vez con internet; desde ahí funciona sin conexión.

### Android
1. Abre la dirección en **Chrome**.
2. Menú **⋮** → **Instalar app** (o **Agregar a la pantalla principal**).

### PC (Windows, Mac o Linux)
1. Abre la dirección en **Chrome** o **Edge**.
2. Instálala:
   - **Chrome:** ícono de instalar en la barra de direcciones (pantalla con flecha) → **Instalar**.
   - **Edge:** menú **···** → **Aplicaciones** → **Instalar este sitio como aplicación**.
3. Queda en el menú Inicio y en el escritorio, abre en su propia ventana y funciona sin internet.

Firefox puede usarla, pero no instalarla como app.

También puedes abrir `index.html` con doble clic: todo funciona, pero así no se instala
ni queda guardada para usarse sin internet.

## Uso

### Atajos de teclado (PC)
| Tecla | Acción |
|---|---|
| Espacio | Iniciar / pausar |
| → | Siguiente bloque |
| ← | Bloque anterior |
| Esc | Salir del temporizador |

### Consejos
- En el iPhone quita el **modo silencio** y sube el volumen para escuchar pitidos y voz.
- La pantalla se mantiene encendida mientras corre la rutina (en iPhone, iOS 16.4 o más reciente).
- Si bloqueas el teléfono o cambias de ventana, al regresar el temporizador se pone al día solo.

## Archivos
- `index.html` — la app completa (HTML, CSS y JavaScript sin dependencias)
- `manifest.webmanifest` — nombre, ícono y colores de la app instalada
- `sw.js` — service worker que guarda la app para usarla sin internet
- `icons/` — íconos de la app
- `.nojekyll` — hace que GitHub Pages publique los archivos tal cual

## Tecnología
HTML, CSS y JavaScript puro, sin frameworks ni paso de compilación.

- **Web Audio API** — pitidos generados con oscilador
- **Speech Synthesis API** — voz en español (es-MX)
- **Wake Lock API** — evita que se apague la pantalla
- **Service Worker + Web App Manifest** — instalación y uso offline

## Publicación (GitHub Pages)
1. En el repositorio entra a **Settings → Pages**.
2. **Source:** Deploy from a branch → rama `main`, carpeta `/ (root)` → **Save**.
3. En uno o dos minutos queda en https://ingsivan.github.io/spinning-app/

GitHub Pages es gratis en repositorios públicos; en privados requiere GitHub Pro.

## Editar rutinas
Las rutinas están en el arreglo `ROUTINES` dentro del `<script>` de `index.html`.
Cada bloque se define así:

```js
S('Sprint', 30, '110+', 9, 'Sentado', '¡Todo! Resistencia media, sin rebotar en el sillín.')
//  nombre  seg   RPM  esfuerzo posición  consejo
```

`rep(n, [...])` repite un grupo de bloques `n` veces.

## Actualizar la app instalada
Después de cambiar cualquier archivo, sube la versión en `sw.js`:

```js
const CACHE = 'spinning-v1';  // cámbialo a 'spinning-v2', 'spinning-v3', etc.
```

Así los dispositivos donde está instalada descargan la versión nueva la siguiente vez que la abran con internet.
