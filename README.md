# WM Launcher

Launcher de Android con estilo de escritorio Linux: barra superior tipo shell, dock oculto que aparece al deslizar desde abajo, cajón de apps con búsqueda, widgets que se pueden mover, fondos con tema automático y apps en ventanas libres.

## Compilar el APK sin instalar nada (GitHub)

1. Creá un repositorio nuevo en github.com (puede ser privado), por ejemplo `wm-launcher`.
2. Subí todo el contenido de esta carpeta: **Add file → Upload files**, arrastrá los archivos y carpetas y confirmá con **Commit changes**.
   - La carpeta `.github` es necesaria. Si el navegador del teléfono no deja subir carpetas, hacelo desde una computadora o con la app de GitHub Desktop.
3. Andá a la pestaña **Actions**. La compilación arranca sola y tarda unos 4–6 minutos.
4. Cuando termine, el APK queda en **Releases** (columna derecha del repositorio) como `WM-Launcher.apk`. Descargalo desde el teléfono.

## Compilar con Android Studio

Abrí la carpeta con Android Studio, aceptá que configure Gradle y ejecutá **Build → Build APK(s)**.

## Instalar y usar

1. Abrí el APK y permití "instalar apps de fuentes desconocidas" para el navegador o el administrador de archivos. Play Protect puede avisar porque es una app sin publicar: elegí **Instalar de todas formas**.
2. Presioná el botón de inicio y elegí **WM Launcher** como app de inicio predeterminada (o en el launcher: mantener presionado el fondo → Ajustes → Launcher predeterminado).

### Gestos

- Deslizar corto desde abajo: dock.
- Deslizar largo desde abajo: todas las apps con búsqueda (también calculadora, `> comandos` y búsqueda web).
- Mantener presionado el fondo: fondos, widgets y ajustes.
- Mantener presionado un widget: moverlo, cambiar su tamaño o quitarlo.
- Mantener presionada una app: abrir en ventana, fijar en el dock, información o desinstalar.
- Deslizar hacia abajo sobre la barra superior: notificaciones.

### Apps en ventanas

Android solo abre apps en ventanas si el sistema lo tiene activado:

1. Ajustes → Acerca del teléfono → tocá 7 veces **Número de compilación** para activar las Opciones de desarrollador.
2. En Opciones de desarrollador activá **Habilitar ventanas de forma libre** (en algunas versiones también **Forzar que las actividades puedan cambiar de tamaño** o **Forzar modo de escritorio**).
3. Reiniciá el teléfono.

Con eso, WM Launcher abre las apps como ventanas flotantes. El sistema dibuja los bordes y botones de esas ventanas, y cómo se ven depende del fabricante y la versión de Android. Sin esa opción activada, las apps se abren normal a pantalla completa.

## Estructura

- `app/src/main/assets/index.html`: toda la interfaz (HTML/CSS/JS).
- `app/src/main/java/com/wmlauncher/app/MainActivity.java`: pantalla de inicio de Android y puente `Android.*` para JavaScript (lista de apps, íconos, abrir en ventana, batería, RAM, almacenamiento, linterna, volumen, notificaciones).
- `.github/workflows/build.yml`: compilación automática del APK.

## Pendiente para versiones futuras

- Widgets reales de otras apps (AppWidgetHost).
- Controles de música del sistema (requiere permiso de acceso a notificaciones).
- Espacios de trabajo funcionales.
