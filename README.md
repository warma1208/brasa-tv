# Brasa TV

Una pantalla de inicio para Android TV con video de fondo en bucle, reloj, fecha, clima y una barra translúcida de aplicaciones.

**Proyecto de Jorge Marenco · Nicaragua** · [English](README.en.md) · [Licencia MIT](LICENSE)

## Qué funciona

La primera prueba en un Sony Bravia XBR-55X805H con Android TV 10 mostró una chimenea detrás del reloj y los accesos a las aplicaciones. Brasa TV reproduce un MP4 local en silencio, ajusta el video a la pantalla y libera el reproductor al salir. El clima requiere internet. La configuración inicial usa Managua y grados Celsius.

La instalación para varios televisores sigue en pruebas. El cambio de video se hace desde Windows. El selector con el control remoto está pendiente.

## Probar en Windows

1. Compilá el APK como se indica abajo o usá un paquete de instalación que incluya BrasaTV.apk y BrasaTV.cmd. Conservá ambos juntos.
2. Extraé [Platform Tools de Google](https://developer.android.com/tools/releases/platform-tools/) para que la carpeta platform-tools quede junto al archivo CMD.
3. Conectá la PC y tu TV a la misma red. Activá la depuración ADB en el televisor y consultá su IP. El instalador requiere ADB por red en el puerto 5555.
4. Abrí BrasaTV.cmd y elegí 1 para instalar con un MP4 local, 2 para reemplazar la copia del video en Brasa TV o 3 para instalar sin enviar video. Usá un MP4 H.264 de 1080p como punto de partida.
5. Ingresá la IP, autorizá la PC y confirmá el modelo. El instalador abre la pantalla de prueba. Para repetir en otro televisor, elegí 1 de nuevo.

El paquete de código requiere compilación. Cada usuario aporta su video. La prueba abre Brasa TV sin configurar el botón Inicio. Para quitar la aplicación, elegí otra pantalla de inicio si configuraste Brasa TV como predeterminada y desinstalá Brasa TV desde los ajustes de Android.

## Compilar

En Linux o macOS usá Bash, JDK 17, Android SDK Platform 34 y Build Tools 34. Configurá ANDROID_HOME y JAVA_HOME. Ejecutá desde la raíz del repositorio.

```sh
cp config.example.properties config.properties
bash build.sh
```

El resultado es BrasaTV.apk. El script genera una clave de prueba local. Para publicar actualizaciones firmadas usá una clave privada de distribución mediante FREEMYTV_KEYSTORE y FREEMYTV_KEYSTORE_PASS. Android exige la misma firma para actualizar una instalación existente.

## Origen

Adaptación de [Free My TV](https://github.com/simbasjungles/free-my-tv/tree/7e07456fc3c249e0133bacd87a184e1a654127ba). Brasa TV agrega reproducción local con VideoBackdrop, ajustes de contraste, una barra translúcida sobre video y el instalador de Windows. Paquete Android `io.brasatv`.

[Material Symbols](app/assets/LICENSE-Material-Symbols.txt) · [Inter](app/assets/fonts/OFL.txt) · [Cryptocurrency Icons, CC0](https://github.com/spothq/cryptocurrency-icons)
