# Teleprompter

Teleprompter para leer un guion mientras grabas vídeo: velocidad en palabras por minuto, tamaño de letra, interlineado, márgenes, línea de lectura, espejo, cuenta atrás, grabación con la cámara del móvil y ventana flotante sobre la app de cámara.

- **Usarla en el navegador:** https://eljohntones.github.io/teleprompter/ (en Chrome, menú ⋮ › Instalar aplicación).
- **APK para Android:** https://github.com/eljohntones/teleprompter/releases/latest

**Micrófono externo:** conéctalo y elígelo en «Micrófono para grabar»; «Probar micrófono» muestra si llega sonido. El sonido se graba sin cancelación de eco, porque con ella Android suele usar el micrófono del móvil.

**Volumen:** un nivelador (`NIVELADOR`, en un AudioWorklet) mide la voz, la lleva a unos −15 LUFS y limita los picos mientras se graba. Se puede desactivar o ajustar con «Volumen de grabación». Si no arranca, se graba el sonido directo.

Los guiones se guardan solo en el móvil de cada persona; no se envían a ningún sitio.

## Estructura

- `index.html`: la app completa (HTML, CSS y JavaScript en un solo archivo).
- `manifest.webmanifest`, `sw.js`, iconos: lo necesario para instalarla y usarla sin conexión. Al cambiar la app, sube `VERSION` en `sw.js`.
- `android/`: envoltorio Android (Trusted Web Activity) que abre la web a pantalla completa con el motor de Chrome.
- `.github/workflows/android.yml`: compila y firma el APK en GitHub Actions y lo publica en Releases. Necesita los secretos `ANDROID_KEYSTORE_BASE64` y `ANDROID_KEYSTORE_PASSWORD`.

La verificación que quita la barra de dirección está en el repositorio `eljohntones.github.io`, en `.well-known/assetlinks.json`.
