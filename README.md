# Pipo Music Player — descargas y actualizaciones

Aquí se publican las versiones de **Pipo Music Player**. Las apps leen `version.json` para avisar cuando hay una
versión nueva.

## Android

**[Descargar Pipo para Android 1.19.0](https://raw.githubusercontent.com/Ars-Pingendi/pipo-actualizaciones/main/android/PipoMusicPlayer-1.19.0.apk)**

1. Abre el archivo descargado y permite «Instalar apps desconocidas» si Android lo pide.
2. Si ya tenías Pipo, se instala encima: conservas tus listas, favoritos y tu clave.
3. YouTube, las descargas, la Jam y el karaoke se activan con tu clave en **Ajustes › Activación**.
   Pídela a quien te vendió Pipo.

Desde la versión 1.19.0, Pipo te avisa solo cuando hay una actualización (también en **Ajustes › Buscar actualizaciones**).

## Cómo se publica una versión (para quien mantiene Pipo)

1. Copiar el APK nuevo a `android/PipoMusicPlayer-<versión>.apk` (firmado con la misma llave de siempre).
2. En `version.json`: `version`, `codigo` (el versionCode), `apk`, `sha256` y `tamano` del archivo y `notas`.
3. `minimo` (opcional): versionCode mínimo. Las versiones más viejas no pueden cerrar el aviso hasta actualizar.
   Úsalo con cuidado; con `0` el aviso siempre se puede posponer.
