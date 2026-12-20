# Lecciones de los repos -portmaster de Smok8

Estudio de los 10 repos de github.com/Smok8 hechos con otros agentes
(barajas, pychess, pokerth, openarena, hedgewars, assaultcube,
extreme-tux-racing, goody_the_remake-android, bitfighter, soldat-poc),
leídos el 2026-12-19. Solo lectura; nada modificado en sus repos.

## Corrección importante a nuestro flujo

- **`port.json` `"version": 4`**, no 2: es la versión del esquema
  PortMaster (máximo 4); valores mayores hacen que autoinstall falle
  sin extraer nada (hedgewars, extreme-tux, goody, openarena). Nuestros
  paquetes llevaban 2 y funcionaban, pero 4 es el valor de la casa.
  La versión del port va en el nombre del zip. `attr.reqs` es solo
  hardware, nunca runtimes (pokerth).

## Por repo

### barajas (LÖVE 11.5, juegos propios)
- No compilar: runtime `love_11.5` de PortMaster; zip solo con el
  juego (97 KB). Todo dibujado por código, sin assets ni shaders:
  nada que la Mali rechace.
- Controles de una sola fuente: botones crudos H700 (A=4 B=5 Y=6 X=7
  L1=8 R1=9 Select=10 Start=11), sin mezclar API gamepad SDL (duplica
  eventos). Cruceta hat+ejes umbral 0,45, flanco, Select+Start en el
  propio juego.
- Audio generado por código con pcall: si falla, el juego sigue.
- Harness de prueba solo en copia de test, nunca en el zip.

### pychess (Python 3.13 + GTK3, WestonPack)
- GTK sin GL: modo WestonPack `drm gl kiosk system`; modos crusty
  headless solo presentan GL/EGL y el raster X11 sale negro.
- Español real exige locale real generado con localedef en el bundle;
  sin él, gettext de C ignora LANGUAGE.
- Bundle nativo aarch64 en Docker Debian trixie: cierre ldd
  dereferenciado, sin libGL/EGL (las pone WestonPack), y lo que ldd
  no ve: typelibs GI, loaders gdk-pixbuf, iconos, fuentes, locale,
  base MIME.
- **Nunca exportar LD_LIBRARY_PATH** con glibc empaquetada: envenena
  binarios del firmware. Libs solo al cliente por `--library-path`
  del loader propio; wrappers solo con builtins del shell y unset
  LD_PRELOAD/LD_LIBRARY_PATH antes de exec. Probar con el entorno que
  westonwrap inyecta, no solo limpio.
- Menús GTK: Return activa el botón por defecto, no el enfocado;
  A debe pulsar programáticamente el control sombreado. Recorrido de
  foco explícito, marco visible.
- L2/R2: lógica probada ≠ eslabón físico; no anunciar gatillos sin
  log de teclas en hardware real.

### pokerth (Qt 6.8/QML, WestonPack crusty)
- Decidir cliente con evidencia: QML 380 MB RSS viable, Widgets
  92 MB pero mesa 1024×621 no cabe. Build nativo aarch64 Docker
  trixie (Qt 6.8.2, glibc 2.41).
- Parches QML mínimos 640×480: isMobile, fullscreen, defaults
  español, SafeArea a 0 en Qt 6.8.
- Recorte datos 108→8 MB con criterio RAM; cierre ldd de binario y
  cada plugin QML, excluyendo GL/EGL/GBM/DRM de Debian.
- Loader+glibc propios en raíz de GAMEDIR (Qt deduce datos de
  /proc/self/exe).
- Saga GL: --library-path sustituye LD_LIBRARY_PATH (incluir rutas
  GL de WestonPack); glvnd vs crusty solo libGL (glshim symlinks en
  runtime); ocultar plugin EGL de Qt; ningún argumento a westonwrap
  con `;` o espacios; render software no presenta en Weston headless.
- Foco QML: KeyNavigation explícito, scroll sigue al foco, SpinBox
  reenvía Up/Down, atajos de mesa para cantidad.

### openarena (ioquake3)
- Motor/gamecode/datos separados; .pk3 intactos = compatibilidad
  pure con servidores/mods.
- Build nativo ARM Ubuntu 22.04: GLIBC máx 2.34. Renderer GL1 como
  .so dlopen: parches pequeños recompilando solo renderer.
- Receta SDL/Mali: ventana visible, FULLSCREEN_DESKTOP,
  SDL_GL_ResetAttributes, depth16 stencil0 sin MSAA, sin perfil,
  **un único intento** de ventana/contexto; recrear superficies EGL
  aborta en Mali fbdev.
- gl4es una sola copia libGL+libEGL; LIBGL_ES=1 BATCH NOERROR
  FASTMATH VSYNC. Clear de color cada frame contra hall of mirrors.
- Twin-stick por gptokeyb (stick derecho también cursor menús),
  joystick nativo off. gptokeyb nombra por posición: .gptk cruzado.
- Audio por sondeo Pulse→PipeWire→ALSA→null con log.
- LAN: bot_minplayers rellena y retira bots; misma versión/.pk3.

### hedgewars (frontend Python + IPC)
- No portar frontend Qt: motor Pascal + frontend Python mínimo por
  TCP localhost. Config completa antes de responder `!` al `?`;
  61 mensajes; dificultad 1 dura, 5 fácil.
- Menú SDL2 por ctypes, atlas fuente prerenderizado, sin pygame;
  fallback partida predefinida si el menú falla.
- Un .gptk para menú y partida: remapear en menú, no leer mando SDL
  además (duplica).
- Librerías SDL mínimas compiladas (image solo PNG, mixer solo
  OGG/WAV stb_vorbis, ttf sin HarfBuzz): cierre fuera solo SDL2,
  libc, libm, libz. GLIBC 2.34.
- No recortar datos por intuición: quitar fuente CJK mató el motor.

### assaultcube (Cube FPS)
- Cross con .deb arm64 extraídos dpkg-deb -x, --allow-shlib-undefined.
- Sin -ffast-math (cuelgues g++). -DAC_NO_X11.
- Bug gl4es glMultiDrawArrays(GL_QUADS): parche una línea reutilizado
  en Hedgewars/OpenArena. mergestrips 0.
- No leer depth buffer en GLES: disparos por rayo CPU.
- Fuente menú escalable solo en menú. Traducción CubeScript solo
  etiquetas visibles.
- Lanzador fuerza ajustes idempotentes; documentar que pisa menú.
- Assets solo dentro de paquete oficial: para PortMaster oficial,
  descargar datos al instalar.

### extreme-tux-racing (shim SFML→SDL2)
- Decisión por inventario de uso sf:: (~19.900 líneas): capa sf::
  propia sobre SDL2 con la superficie exacta usada; cabeceras shim
  de 2 líneas con -Ishim delante.
- Semántica SFML: ortho origen arriba-izquierda, texturas v=0 arriba,
  FBO excepción marcada. FBO por SDL_GL_GetProcAddress.
- stb_image/vorbis en vez de SDL_mixer y su cadena. GLU empaquetada
  pide libGL.so.1 nunca libOpenGL.so.0: auditar DT_NEEDED de libs.
- Mando traducido a teclas que el juego ya entiende, histéresis.
- Autotest por entorno en el shim (teclas/botones/captura por frame).
- Zip determinista assemble.py: orden/fecha/permisos fijos, auditoría
  ningún .so <10 KB (symlink sin dereferenciar).
- Riesgo: glibc 2.38/GLIBCXX 3.4.32 sin bundlear = nuestro fallo
  Frogatto/Warmux en Knulli viejo. Auditar y bundlear/shim.

### goody (BennuGD2, Android + PortMaster)
- Port = intérprete bgdi + módulos; juego bytecode .dcb compilado en
  host, tamaño como checksum de cordura.
- Backend USE_SDL2 GLES2, nunca SDL_gpu (negro en Adreno).
- Un parche de juego para todas las plataformas; ojo CRLF/latin-1.
- Android: Docker, NDK 27, API 21, 4 ABI, assets/game.dcb nombre
  obligatorio, APK autocontenido sin permisos. .gdg gzip con misma
  extensión: descomprimir antes de empaquetar (negro con música).
- Base común, dos empaquetados; criterio de una plataforma a la otra.

### bitfighter (GLES nativo)
- Si hay GLES nativo, evitar gl4es: USE_GLES+LEGACY_GL directo Mali.
- LuaJIT incluido no arm64: empaquetar 2.1 arm64 o no hay bots.
- Twin-stick nativo mejor que gptokeyb; añadir gptokeyb solo Select
  duplicó Esc. Implementar Select+Start nativo.
- Auditar todas las pantallas (error, editor, chat, keydef), no solo
  menús. Servicios online caídos no deben bloquear.
- La ruta real de config manda: sembrar en el ini que lee standalone.

### soldat-poc (OpenSoldat)
- Sin servidor embebido: lanzador arranca servidor local + bots y
  conecta cliente. Root en Knulli: parche con env solo servidor.
- PascalScript revienta aarch64: BUILD_SCRIPTCORE=0, bots no lo usan.
- Overlay PhysFS para traducción sin tocar .smod. .mo gettext sin
  hash = EDivByZero en FreePascal: generar tabla PJW.
- Menús de clic: navegación cruceta, auto-entrada equipo, binds
  inalcanzables movidos. Aun así puntería ratón con stick difícil:
  que arranque no basta si el esquema no encaja.

## Patrón común / qué cambia en nuestro flujo

1. port.json version 4 fijo; validador autoinstall + MD5/SHA final.
2. Lanzador defensivo: GAMEDIR por candidatos con fichero centinela,
   log antes de cualquier salida, HOME en el port, config sembrada
   solo si no existe o migración de defecto exacto sin pisar usuario.
3. gptokeyb posicional: .gptk cruzado A/B X/Y por rótulo físico.
4. Build nativo ARM en sistema viejo (Ubuntu 22.04/Debian) para
   GLIBC ≤2.34 cuando se pueda; si no, bundlear libstdc++/shim.
   Auditar DT_NEEDED y símbolos de todos los ELF y libs empaquetadas.
5. Zip determinista: orden/fecha/permisos fijos, dereferenciar
   symlinks, auditoría .so <10 KB, diff entradas entre versiones.
6. GLES nativo > gl4es; shim por inventario de superficie usada;
   autotest por entorno en el shim.
7. Audio por sondeo con log y fallback dummy, nunca a ciegas.
8. Pruebas por capas declarando qué no prueba cada una; ROCKNIX no
   darlo por compatible sin probarlo (todos confirman solo Knulli).
9. Datos: no recortar por intuición; auditar referencias; licencia
   assets separada de código.
10. Menús: foco visible, recorrido explícito, A pulsa enfocado,
    todas las pantallas, servicios caídos no bloquean.
