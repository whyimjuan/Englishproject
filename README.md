# Caroling Chill Festival · Traducción en vivo

Página para proyectar subtítulos traducidos en tiempo real (Instituto Tlaquepaque).

- Abrir en **Google Chrome o Edge** (computadora), dar clic en **Iniciar** o presionar la **barra espaciadora** y permitir el micrófono.
- Teclas: `Espacio` iniciar/detener · `+` / `-` tamaño de letra · `F` pantalla completa.
- Requiere internet (reconocimiento de voz de Chrome + traducción).

Sitio estático: `index.html` + `logo.jpg`. En Cloudflare Pages no necesita comando de compilación; directorio de salida: `/`.

## Modo guion
`guion.js` tiene todas las líneas del guion del MC con su traducción al español.
Cuando la página reconoce una línea del guion, muestra la traducción ya escrita; si alguien improvisa, usa traducción automática.
- `→` / `Re Pág` siguiente línea · `←` / `Av Pág` línea anterior (sirve con un control/clicker de presentaciones).
- Botón **Guion: sí/no** para activarlo o desactivarlo.
- Para corregir una traducción, edita el texto en español en `guion.js`.
