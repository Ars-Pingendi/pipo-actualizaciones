# Pipo Music Player — descargas y actualizaciones

Aquí se publican las versiones de **Pipo Music Player**. Las apps leen `version.json` para avisar cuando hay una
versión nueva.

## Android

**[Descargar Pipo para Android 1.20.1](https://github.com/Ars-Pingendi/pipo-actualizaciones/releases/download/android-v1.20.1/PipoMusicPlayer-1.20.1.apk)**

1. Abre el archivo descargado y permite «Instalar apps desconocidas» si Android lo pide.
2. Si ya tenías Pipo, se instala encima: conservas tus listas, favoritos y tu clave.
3. YouTube, las descargas, la Jam y el karaoke se activan con tu clave en **Ajustes › Activación**.
   Pídela a quien te vendió Pipo.

Desde la versión 1.19.0, Pipo te avisa solo cuando hay una actualización (también en **Ajustes › Buscar actualizaciones**).

## Windows 10 y 11

**[Descargar Pipo para Windows 1.8.1](https://github.com/Ars-Pingendi/pipo-actualizaciones/releases/download/windows-v1.8.1/PipoMusicPlayer-Setup-1.8.1.exe)**
— si Windows SmartScreen avisa: «Más información» › «Ejecutar de todas formas».

## Mac

**[Mac con chip Apple (M1, M2…)](https://github.com/Ars-Pingendi/pipo-actualizaciones/releases/download/macos-v1.7.0/PipoMusicPlayer-Mac-arm64-1.7.0.dmg)**
· **[Mac con Intel](https://github.com/Ars-Pingendi/pipo-actualizaciones/releases/download/macos-v1.7.0/PipoMusicPlayer-Mac-x64-1.7.0.dmg)**
— abre el DMG y arrastra Pipo a Aplicaciones.

## Linux (x64)

**[Ubuntu, Debian, Linux Mint, Pop!_OS, Zorin (.deb)](https://github.com/Ars-Pingendi/pipo-actualizaciones/releases/download/linux-v1.9.0/PipoMusicPlayer-Linux-1.9.0.deb)**
— doble clic para instalar (o `sudo apt install ./PipoMusicPlayer-Linux-1.9.0.deb`).
· **[Cualquier distribución (AppImage)](https://github.com/Ars-Pingendi/pipo-actualizaciones/releases/download/linux-v1.9.0/PipoMusicPlayer-Linux-1.9.0.AppImage)**
— clic derecho › Propiedades › «Permitir ejecutar», y doble clic.

Desde Windows y Mac 1.7.0 y en Linux, Pipo también avisa solo cuando hay una versión nueva. Todas las versiones están en
[Releases](https://github.com/Ars-Pingendi/pipo-actualizaciones/releases).

## Cómo se publica una versión (para quien mantiene Pipo)

**Windows, Mac y Linux** se publican solos: el flujo de publicación del repositorio privado sube los instaladores a una
Release de aquí y actualiza `version.json`. **Android**:

1. Copiar el APK nuevo a `android/PipoMusicPlayer-<versión>.apk` (firmado con la misma llave de siempre).
2. En `version.json`: `version`, `codigo` (el versionCode), `apk`, `sha256` y `tamano` del archivo y `notas`.
3. `minimo` (opcional): versionCode mínimo. Las versiones más viejas no pueden cerrar el aviso hasta actualizar.
   Úsalo con cuidado; con `0` el aviso siempre se puede posponer.
