# Knytt Classic para PortMaster: cómo se hizo

Fecha: 18-12-2026. Objetivo: RG40XX H (H700 aarch64, 1 GB, 640×480,
Knulli Firefly/ROCKNIX). Resultado: zip BYOF v1
`knytt-classic-v1.zip` (~1 MB, sin el juego dentro), pendiente de prueba
con los archivos reales en consola.

## 1. Qué es y licencia

Knytt Classic (Bit Kid, 10-08-2026) es la reconstrucción pixel-perfect
del Knytt de Nifflas (2006): +1.500 pantallas, modos UltraTough, Knytt
XH y Brutally Unfair, mando completo remapeable, filtros CRT/LCD.
Motor FNA/SDL3 de Bit Kid, el mismo estudio que Chasm.

Licencia: **freeware gratuito con copyright** (© 2026 Bit Kid, Inc.).
Se descarga gratis en Steam (app 2656050) y GOG (producto 1940274368,
instalador Linux 1.004), pero no hay permiso de redistribución. Por
tanto el port sigue el patrón BYOF de Chasm/Celeste: el zip lleva
launcher, librerías y metadatos; el juego lo aporta cada usuario desde
su cuenta. No se empaquetó ningún dato del juego.

Intentos de descarga para probar, documentados:

- Steam anónimo (DepotDownloader 3.4.0, depot Linux 2656053): la cuenta
  anónima no tiene licencia del juego gratuito ("not available from
  this account"); hace falta cuenta Steam que lo haya reclamado.
- GOG: la API pública lista el instalador Linux 1.004 (76.546.048
  bytes), pero el enlace de descarga redirige a login.
- SteamCMD oficial es 32 bits y el host no tiene loader i386.

Consecuencia: **no se pudo probar el juego real** ni en x86_64 ni en
ARM. Todo lo verificado es del envoltorio (librerías, launcher, zip).
El siguiente paso es que el usuario descargue el instalador GOG Linux y lo
copie a `gamedata/` (o pase el instalador para probarlo aquí).

## 2. Patrón FNA en PortMaster

Guía oficial: https://portmaster.games/contribute/porting/engines/fna/

- Los juegos FNA son assemblies .NET que corren sobre el runtime
  `mono-6.12.0.122-aarch64.squashfs` de PortMaster (aarch64 only).
- Capa gestionada (`FNA.dll` del juego) vía `MONO_PATH`; capa nativa
  (`libFNA3D`, `libFAudio`, `libtheorafile`) vía `LD_LIBRARY_PATH`.
- **FNA 25.03 hizo SDL3 el defecto** y la RG trae SDL2. Dos interruptores
  que deben coincidir: compilar las nativas contra SDL2
  (`-DBUILD_SDL3=OFF`) y forzar el backend en runtime
  (`FNA_PLATFORM_BACKEND=SDL2`). El `FNA.dll` trae ambos backends.
- Chasm (mismo estudio) es el precedente BYOF: runtime Mono, extracción
  del instalador GOG en primer arranque, `bind_directories` para
  guardados, stub de Steamworks. Su FNA es viejo (SDL2 nativo); aquí las
  nativas se compilaron actuales porque el juego es de 2026.

Decisión clave: **conservar el `FNA.dll` que trae la copia del usuario**
(versión emparejada con su build) y sustituir solo las nativas por
builds aarch64/SDL2 de la misma era. Solo se borran assemblies de
sistema (`System*.dll`, `mscorlib.dll`, `Mono.*.dll`).

## 3. Build de librerías nativas aarch64

Fuente: FNA 26.12 oficial
(https://github.com/FNA-XNA/FNA/releases/download/26.12/FNA-2612.zip,
SHA-256 `f8ca52b7cf70b8323a2fff60a23567c052b46ac59a14723c4a2ed4443f742cd3`),
con submodules FNA3D, FAudio y Theorafile incluidos.

Entorno: clang cross `--target=aarch64-linux-gnu` con sysroot/prefijo
arm64 reutilizado de Warmux (`<prefijo-arm64-de-warmux>`,
SDL2 de Ubuntu noble) y toolchain CMake en `work/toolchain-aarch64.cmake`.

```bash
export PKG_CONFIG_PATH=<arm64-prefix>/usr/lib/aarch64-linux-gnu/pkgconfig:<arm64-prefix>/usr/share/pkgconfig
export PKG_CONFIG_SYSROOT_DIR=<arm64-prefix>
cmake -S FNA/lib/FNA3D -B work/build-FNA3D \
  -DCMAKE_TOOLCHAIN_FILE=work/toolchain-aarch64.cmake \
  -DCMAKE_BUILD_TYPE=Release -DBUILD_SDL3=OFF
cmake --build work/build-FNA3D -j4
# igual para FAudio
# Theorafile no trae CMake: make con CC=cross
make -C work/build-theorafile CC=<cross-bin>/aarch64-cc -j4
```

Resultado, todo ELF aarch64, solo depende de `libSDL2-2.0.so.0` y libc
del CFW, GLIBC máximo 2.17 (FNA3D/FAudio) y 2.29 (Theorafile):

- `libFNA3D.so.0` (435 KB), `libFAudio.so.0` (281 KB),
  `libtheorafile.so` (330 KB).
- `libsteam_api.so` y `libsteam_api64.so`: stub cero de FNAPatches
  tomado del port de Axiom Verge (aarch64), para que los logros de
  Steam no tumben el arranque. Son copias reales, no symlinks.

Truco aprendido en TORCS: **cero symlinks en el zip**; `/userdata` es
exFAT y un symlink se extrae como texto de 10 bytes. Las librerías van
con su nombre SONAME como fichero real.

## 4. Launcher

`Knytt Classic.sh`, patrón Chasm adaptado:

1. Detecta `controlfolder`, carga `control.txt`, `tasksetter`, mod del
   CFW y `get_controls`.
2. Log a `knytt-classic/log.txt` con fecha, uname, CFW y resolución.
3. Primer arranque: si hay `knytt_classic_*.sh` en `gamedata/`, lo
   extrae con `unzip` (el instalador GOG Linux es un zip con cabecera
   mojosetup) y busca el juego en `data/noarch/game`, `data/noarch`,
   `game` o raíz; marca `.gog_extracted`.
4. Localiza el assembly: `Knytt Classic.exe`, `KnyttClassic.exe`,
   `Knytt.exe` o el primer `.exe` que no sea instalador. Si no hay
   juego, mensaje claro con instrucciones y salida 1.
5. Monta el runtime Mono squashfs en `$HOME/mono` (desmonta antes por
   si quedó de un crash); si falta, error claro.
6. Guardados dentro del port con `bind_directories`:
   `~/.local/share/Knytt Classic` → `savedata/`,
   `~/.config/Knytt Classic` → `conf/`.
7. Entorno: `MONO_PATH=gamedata`,
   `LD_LIBRARY_PATH=libs:$monodir/lib`, `FNA_PLATFORM_BACKEND=SDL2`,
   `FNA3D_FORCE_DRIVER=OpenGL`, `FNA3D_OPENGL_FORCE_ES3=1`, sin eventos
   táctiles como ratón.
8. `$GPTOKEYB "mono" &` (Select+Start sale) y
   `mono --ffast-math -O=all <assembly>`; al salir mata gptokeyb,
   desmonta Mono y `pm_finish`.

## 5. Empaquetado

```
knytt-classic-v1.zip
├── Knytt Classic.sh
├── port.json          (name=knytt-classic-v1.zip, version=2 esquema,
│                       runtime mono, rtr=false, porter Smok)
├── README.md          (español, instalación BYOF y controles)
├── gameinfo.xml       (image ./knytt-classic/cover.png)
├── cover.png / screenshot.png   (640×480, captura oficial GOG)
└── knytt-classic/
    ├── cover.png / screenshot.png
    ├── gamedata/      (placeholder con instrucciones)
    ├── libs/          (FNA3D, FAudio, Theorafile, stub Steam)
    ├── conf/ savedata/
    └── licenses/      (FNA, FNA3D, FAudio, Theorafile, Mono...)
```

Cover/screenshot: captura oficial de GOG (1920×1080) recortada a 4:3 y
reescalada a 640×480 PNG, en raíz y dentro de la carpeta del juego.

## 6. Verificación

- Librerías: `file` aarch64, `readelf` NEEDED solo SDL2/libc, GLIBC
  máximo 2.29, sin referencias a SDL3.
- Launcher: `bash -n` OK; lógica de extracción GOG simulada con un
  instalador falso `data/noarch/game/Knytt Classic.exe`.
- Zip: `unzip -t` sin errores, layout `ports/knytt-classic/` sin
  duplicar, bits ejecutables dentro del zip, **cero symlinks**,
  SHA-256 final registrado en la entrega.

## 7. Sin probar y riesgos

- El juego real: sin archivos no se probó menú, partida, mando, audio,
  rendimiento ni guardados. Es el hueco principal.
- Nombre exacto del assembly y estructura del instalador GOG 1.004:
  el launcher detecta varias opciones, pero puede fallar si difieren.
- Que el build sea .NET Framework/Mono y no .NET 8: si fuera .NET
  moderno, Mono 6.12 no lo corre y habría que replantear (la guía FNA
  de PortMaster dice que aún no hay ruta dotnet documentada).
- Versión de FNA del juego frente a nativas 26.12: emparejadas por era,
  sin confirmar con el juego delante.
- Ruta real de guardados/config: se enlazan dos candidatas; confirmar
  en consola dónde escribe.

## 8. Reproducir

1. Descargar FNA 26.12 y verificar SHA.
2. Compilar FNA3D/FAudio con `-DBUILD_SDL3=OFF` y Theorafile con el
   cross clang y sysroot arm64 con SDL2 (comandos en §3).
3. Copiar nativas a `knytt-classic/libs/` con nombre SONAME, sin
   symlinks; añadir stub Steam aarch64.
4. Escribir launcher, README, port.json, gameinfo y cover 640×480.
5. Zip, verificar `unzip -t`, symlinks, ejecutables y SHA-256.
6. Probar con el instalador GOG real en la RG y ajustar assembly,
   guardados y mando según el log.

## 9. v1.1 (19-12-2026): el juego usa SDL3 directamente

La v1 se probó en RG real (Knulli Firefly, log de Smok): launcher y
Mono OK, assembly `Knytt Classic.exe` encontrado, pero muerte inmediata:

```
System.DllNotFoundException: libSDL3.so.0
  at SDL3.SDL.SDL_GetPlatform()
  at Ingen.Program.Main
```

Lección: aunque FNA trae backend SDL2, el juego de Bit Kid llama a
SDL3 por su cuenta (trae `sdl3.dll` gestionado) antes incluso de FNA.
Forzar `FNA_PLATFORM_BACKEND=SDL2` no basta si el propio juego pide
`libSDL3.so.0`. Hay que llevar SDL3 nativo aarch64.

Arreglo v1.1 (`knytt-classic-v1.1.zip`, ~3,3 MB, SHA-256
`09b18116fec9cadbc78ed7f452a8a5a715e4020d0370e84e5c4bf922ee2457d6`):

- SDL3 3.4.22 oficial (tarball SHA-256
  `60311d7eb782ba4db8dcf29c01c25e04071973a464a31dd96016dcdbe3ec9427`)
  compilado cross clang aarch64 con el mismo sysroot arm64:
  `SDL_UNIX_CONSOLE_BUILD=ON`, vídeo KMSDRM (deps dinámicas:
  libdrm/GBM/EGL por dlopen), sin X11/Wayland/Vulkan/GPU, OpenGL+GLES,
  audio ALSA/PulseAudio dinámicos, joystick/hidapi. Solo NEEDED
  libc/libm; GLIBC máx 2.38 por símbolos `__isoc23_*` y `fmod/fmodf`
  de los headers nuevos.
- Shim `libknytt-compat.so` vía LD_PRELOAD (patrón TORCS/Frogatto,
  fuente en `work/glibc-compat.c`) que aporta esos símbolos con tag
  GLIBC_2.38 sobre entradas GLIBC_2.17, para CFW con glibc vieja.
- FNA3D/FAudio 26.12 recompilados con `-DBUILD_SDL3=ON` y
  `SDL3_INCLUDE_DIRS`/`SDL3_LIBRARIES` apuntando al prefijo SDL3
  propio; NEEDED `libSDL3.so.0`, GLIBC máx 2.17. Theorafile y stub
  Steam sin cambios. Se conserva el `FNA.dll` del usuario.
- Librerías en `knytt-classic/libs.aarch64/` con nombre SONAME y copia
  `.so` real (cero symlinks, exFAT), licencia SDL3 añadida.
- Launcher: fuera `FNA_PLATFORM_BACKEND=SDL2` (unset; SDL3 es el
  defecto de FNA), LD_LIBRARY_PATH a `libs.aarch64`, diagnóstico en
  log (ls de libs, LD_LIBRARY_PATH/PRELOAD, ldd de SDL3/FNA3D/FAudio)
  y reintento una vez con `SDL_VIDEO_DRIVER=kmsdrm` explícito si el
  primer intento sale con error. BYOF, extracción GOG y guardados
  igual que v1.

Verificación sin el juego (sigue sin haber cuenta para descargarlo):
programa aarch64 de prueba bajo QEMU con LD_PRELOAD del shim carga
libSDL3/libFNA3D/libFAudio/libtheorafile, `SDL_GetPlatform=Linux`,
versión 3004022 (3.4.22) y `SDL_Init` vídeo+audio dummy OK. Zip:
`unzip -t` OK, cero symlinks, ejecutables dentro del zip, layout
simulado `ports/` con cover en `./knytt-classic/cover.png`, `bash -n`.

Sin probar: el juego real en RG (arranque KMSDRM/GBM en Knulli
Firefly, GLES de FNA3D, audio, mando, rendimiento, guardados). Si
falla, log completo de `ports/knytt-classic/log.txt`, que ahora trae
el diagnóstico de librerías.

## v1.2 (19-12-2026): SDL3 no tiene driver para el H700/Knulli

La v1.1 falló en la RG real (log de Smok, Knulli Firefly): SDL3 y
FNA3D/FAudio cargaban, pero `SDL_Init` murió con `No available video
device` y, forzando `SDL_VIDEO_DRIVER=kmsdrm`, `kmsdrm not available`.

Causa raíz, con evidencia:

- Nuestro `libSDL3.so.0` **sí** llevaba KMSDRM compilado
  (`SDL_KMSDRM=ON`, `SDL_VIDEO_DRIVER_KMSDRM_DYNAMIC="libdrm.so.2"`,
  `..._DYNAMIC_GBM="libgbm.so.1"` en el build config; símbolos
  `KMSDRM_*` en el binario). En SDL3, `kmsdrm not available` significa
  que `KMSDRM_CreateDevice` devolvió NULL: no encuentra `/dev/dri/card*`
  usable o no puede cargar libdrm/libgbm.
- El Allwinner H700 con Knulli (kernel 4.9, fork de Batocera) **no
  expone DRM/KMS**: no hay `/dev/dri`, ni `libdrm`/`libgbm`; la pantalla
  es el framebuffer legacy `/dev/fb0` con el blob Mali (fbdev winsys).
  SDL3 upstream no tiene driver fbdev/mali (solo kmsdrm, offscreen,
  dummy, evdev en nuestro build, confirmado con el diagnóstico).
  Empaquetar libdrm/libgbm de Mesa no arregla nada: sin nodo DRM en el
  kernel no hay KMS que abrir, y el GBM de Mesa no habla con el blob
  Mali fbdev.
- El SDL2 del firmware sí trae el driver `mali` (parche mali-fbdev de
  Batocera/Knulli), que es el que usan Warmux/Edgar en esa misma RG.

Arreglo v1.2, sin código de terceros nuevo:

- El `FNA.dll` del juego trae **ambos** backends y elige en runtime con
  `FNA_PLATFORM_BACKEND=SDL2`. El launcher lo exporta, así que ventana,
  GL y audio van por el SDL2 del CFW (mali en Knulli, kmsdrm en
  ROCKNIX).
- FNA3D/FAudio vuelven a las builds contra SDL2 de la v1
  (`NEEDED libSDL2-2.0.so.0`, GLIBC máx 2.17).
- `libSDL3.so.0` se queda en `libs.aarch64/` solo para las llamadas
  SDL3 directas del juego (`SDL_GetPlatform` y compañía), que fueron el
  fallo de la v1.
- Reintentos del launcher: backend SDL2 tal cual, luego
  `SDL_VIDEODRIVER=mali`, y `kmsdrm` solo si existe `/dev/dri/card0`.
- Diagnóstico ampliado en el log: `/dev/dri`, `/dev/fb0`, libs gráficas
  del sistema y `knytt-diag.aarch64` (fuente en `work/knytt-diag.c`),
  que lista los drivers de vídeo SDL2/SDL3 y el dlopen de
  libdrm/libgbm/libEGL/libGLESv2/libmali sin abrir ventana.
  Verificado bajo QEMU aarch64: corre y lista los drivers SDL3
  (`kmsdrm offscreen dummy evdev`); QEMU no prueba el driver mali real.

Zip: `knytt-classic-v1.2.zip`, ~3,3 MB, SHA-256
`b877543171808937c37fcaa6e551673c4b9d53d61e66626ed68f30fa1be52ae0`,
cero symlinks, layout simulado OK. Sin probar en RG real: arranque con
backend SDL2/mali, GLES de FNA3D sobre el blob, audio, mando y
guardados. Si falla, el log nuevo trae el diagnóstico completo.

## v1.3 (19-12-2026): interposición de símbolos SDL3 sobre SDL2

La v1.2 avanzó en la RG real (Knulli Firefly): SDL2 del CFW con driver
único `mali`, sin `/dev/dri`, `/dev/fb0` y libEGL/libGLESv2/libmali
presentes. El backend SDL2 de FNA abrió ventana y murió con SIGSEGV en
`libFNA3D.so.0: OPENGL_CreateDevice` → `strcmp`, en los dos intentos.

Causa raíz, con evidencia:

- Desensamblando nuestro `libFNA3D.so.0`, la dirección de retorno del
  crash (`...ab08`) coincide exacta con la instrucción siguiente a
  `SDL_strcmp(SDL_GetCurrentVideoDriver(), "wayland")` en
  `OPENGL_CreateDevice`. El driver devolvía NULL.
- ¿Por qué NULL si el SDL2 del CFW inicializó vídeo (driver `mali`)?
  **Interposición de símbolos**: el juego carga `libSDL3.so.0` global
  antes que FNA3D/FAudio (llamada directa `SDL_GetPlatform`), y los
  símbolos `SDL_*` sin versión de FNA3D/FAudio se enlazan a la primera
  definición del ámbito global, es decir a SDL3, no a su `NEEDED`
  libSDL2. 51 de 63 símbolos SDL de FNA3D y 55 de 66 de FAudio existen
  también en SDL3. El vídeo SDL3 nunca se inicializó (no tiene driver
  para el H700), así que su `SDL_GetCurrentVideoDriver` devuelve NULL
  y `strcmp(NULL, "wayland")` revienta. Igual de mal habrían ido
  `SDL_GL_CreateContext`, `SDL_OpenAudioDevice`, etc., con firmas
  distintas entre SDL2 y SDL3.
- Reproducido en QEMU aarch64 (`work/test-interpose.c`): cargando
  libSDL3 global, luego libSDL2 con vídeo dummy y luego libFNA3D,
  `dlsym(RTLD_DEFAULT, "SDL_GetCurrentVideoDriver")` resuelve a la
  función de SDL3 y devuelve NULL, mientras que por handle SDL2
  devuelve `dummy`.

Arreglo v1.3, sin gl4es (FNA3D ES3 nativo sobre SDL2/mali es el
precedente Chasm/Celeste en H700; gl4es solo haría falta para OpenGL
de escritorio):

- FNA3D y FAudio se **reenlazan** con `-Wl,--wrap=SDL_*` para los 104
  símbolos SDL_* que referencian entre las dos (flags en
  `work/sdl2-wrap-flags.txt`). Sus referencias pasan a `__wrap_SDL_*`.
  Ojo: `objcopy --redefine-syms` no renombra símbolos dinámicos
  indefinidos; por eso el reenlace.
- `libknytt-compat.so` (ya iba en `LD_PRELOAD` por el shim glibc)
  exporta los 104 thunks `__wrap_SDL_*` (generados por
  `work/gen-sdl2-shim.py` en `work/sdl2-shim.c`): saltos de cola a
  punteros resueltos en un constructor con
  `dlopen("libSDL2-2.0.so.0", RTLD_LOCAL)` + `dlsym(handle, ...)`,
  inmune a la interposición y válido en Knulli (mali) y ROCKNIX
  (kmsdrm), porque siempre habla con el SDL2 del firmware.
- Defensa extra en FNA3D (`work/patches/fna3d-null-checks.patch`):
  null-check de `SDL_GetCurrentVideoDriver`, de las cadenas
  `glGetString` y del perfil MojoShader (fallback `glsl120` con log),
  y de la lista de extensiones. Recompilado contra SDL2 como la v1.
- Launcher: mismas rutas e intentos que v1.2, con las variables
  `FNA_*` impresas en el log.

Verificación (QEMU aarch64, `work/test-v13.c`, orden de carga real del
juego: libSDL3 global → SDL2 → FNA3D/FAudio con el shim precargado):

- Con vídeo dummy: `__wrap_SDL_GetCurrentVideoDriver` devuelve
  `dummy` pese a SDL3 cargado primero; FNA3D/FAudio cargan y
  `FAudioCreate` OK.
- Con vídeo offscreen + Mesa llvmpipe: `FNA3D_PrepareWindowAttributes`
  OK, ventana SDL2 creada y **`FNA3D_CreateDevice` crea el dispositivo
  OpenGL ES 3.2** (renderer llvmpipe, perfil MojoShader `glsles3`) con
  libSDL3 cargado antes. Es el camino que en la RG moría en strcmp.
- Zip: `unzip -t` OK, cero symlinks, ejecutables dentro del zip,
  layout simulado `ports/` con cover en `./knytt-classic/cover.png`,
  `bash -n` OK, sin logs.

Zip: `knytt-classic-v1.3.zip`, ~3,3 MB, SHA-256
`8c3d2d849b52b6a7d67c9a2dbe8873288e02d23a526d9ed99851b66e0f74bf67`.

Sin probar: RG real. QEMU no prueba el driver mali fbdev ni el blob
GLES del H700: falta confirmar arranque completo, audio, mando,
rendimiento y guardados en Knulli, y el camino kmsdrm en ROCKNIX. Si
falla, log completo de `ports/knytt-classic/log.txt`.

## v1.4 (19-12-2026): Steamworks.NET nuevo y stub de Steam propio

La v1.3 avanzó en la RG real (Knulli Firefly): gráficos OK, llegó a
`Game Initialize` y murió con:

```
System.EntryPointNotFoundException: SteamInternal_SteamAPI_Init
  at Steamworks.NativeMethods.SteamInternal_SteamAPI_Init(UTF8StringHandle,intptr)
  at Steamworks.SteamAPI.InitEx (System.String& OutSteamErrMsg)
  at Steamworks.SteamAPI.Init ()
  at Ingen.Platforms.Steam.SteamPlatform.Initialize (...)
```

Causa: el juego trae Steamworks.NET de SDK 1.62+ (donde
`SteamAPI_InitEx`/`Init` llaman a `SteamInternal_SteamAPI_Init`), y
nuestro stub era el "stub cero" de FNAPatches tomado de Axiom Verge,
de la era `SteamAPI_Init` a secas: no exportaba ese símbolo y Mono
lanzó EntryPointNotFound sin capturar. Chasm/Celeste no llevan
libsteam: parchean el assembly con Harmony (ChasmPatches/
CelestePatches), por eso no les pasa.

Investigación (web, 19-12-2026):

- Firma: `ESteamAPIInitResult SteamInternal_SteamAPI_Init(const char
  *pszInternalCheckInterfaceVersions, SteamErrMsg *pOutErrMsg)`;
  enum 0=OK, 1=FailedGeneric, 2=NoSteamClient, 3=VersionMismatch.
  Steamworks.NET reserva 1024 bytes para el mensaje y solo inicializa
  contexto/dispatcher si el resultado es OK; si no, `Init()` devuelve
  false. Fuentes:
  https://github.com/rlabrecque/SteamworksSDK/blob/main/public/steam/steam_api.h
  y NativeMethods.cs actual (copia descompilada con EntryPoints
  exactos):
  https://git.escartem.moe/RandomGames/YunyunSyndromeRhythmPsychosis/raw/branch/master/code/com.rlabrecque.steamworks.net/NativeMethods.cs
- Cada método wrapper de interfaz empieza con
  `InteropHelp.TestIfAvailableClient()`: si no hay cliente reintenta
  `CSteamAPIContext.Init()` (que pide primero
  `SteamInternal_CreateInterface(STEAMCLIENT_INTERFACE_VERSION)` y
  aborta si es NULL) y lanza InvalidOperationException **antes** de
  llamar al símbolo flat. Con CreateInterface devolviendo NULL, los
  `SteamAPI_ISteam*_*` son inalcanzables vía Steamworks.NET. Fuente:
  https://github.com/rlabrecque/Steamworks.NET/blob/master/com.rlabrecque.steamworks.net/Runtime/InteropHelp.cs
- Lo que sí llega a nativo sin guarda es el ciclo de vida: Shutdown,
  RestartAppIfNecessary (debe devolver false o el juego sale
  esperando relanzamiento), IsSteamRunning, GetHSteamPipe/User,
  Register/Unregister, ManualDispatch_*, GameServer_*. Esos hay que
  stubearlos sí o sí.
- `steam_appid.txt` junto al ejecutable es el mecanismo de Valve para
  que la librería real sepa el AppID fuera de Steam
  (https://partner.steamgames.com/doc/sdk/api); con el stub es
  inocuo.

Arreglo v1.4: stub propio generado por `work/gen-steam-stub.py`
(fuente `work/steam-stub.c`), compilado cross clang aarch64
`-nostdlib` (sin NEEDED, sin glibc mínima), 1.355 símbolos:

- `SteamInternal_SteamAPI_Init`, `SteamAPI_InitFlat`,
  `SteamAPI_InitEx` y `SteamInternal_GameServer_Init_V2` escriben
  "Steam client not available (PortMaster no-Steam stub)" en el
  buffer de error (si no es NULL) y devuelven 2 (NoSteamClient),
  como la librería real sin cliente. Nunca éxito: no se entrega
  ningún puntero de interfaz.
- `SteamInternal_CreateInterface`, `FindOrCreate*Interface`,
  `SteamClient`, `SteamGameServerClient` y los accesores
  `SteamAPI_Steam*_vNNN` devuelven NULL.
- `SteamInternal_ContextInit` devuelve `p+16` (contrato C++:
  `{fn, counter, ctx}`), con el slot a cero.
- Ciclo de vida completo no-op/false/0; `ManualDispatch_GetAPICallResult`
  pone `*pbFailed=1`; getters con out-params (GetStatInt32/Float,
  GetAchievement, GetUserStat*, ...) ponen a cero y devuelven false;
  getters de cadena devuelven "" o "english";
  `ISteamUtils_GetAppID` devuelve 2656050.
- Se conservan los 72 símbolos viejos de FNAPatches
  (SteamWrapper_*, IJCSteamAPI_*) y se añaden ~1.260 alias
  return-zero de la flat API (UserStats/Friends/Utils/Apps/User/
  RemoteStorage y accesores versionados) como cinturón de seguridad
  para otros bindings.
- Launcher: crea `steam_appid.txt` con 2656050 en gamedata solo si
  falta; nunca sobrescribe el del usuario.
- Licencia del stub en `licenses/steam-stub.LICENSE` (código propio,
  sin código de Valve ni del SDK).

Verificación: test aarch64 bajo QEMU (`work/test-steam-stub.c`)
dlopen del stub empaquetado: Init devuelve 2 con mensaje, buffer NULL
no crashea, símbolos cero devuelven 0, GetStatInt32 pone a cero el
out-param, no-ops de ciclo de vida OK. Zip `unzip -t` OK, cero
symlinks, sin logs, ejecutables dentro del zip, layout simulado
`ports/` con cover en `./knytt-classic/cover.png`, `bash -n` OK.

Zip: `knytt-classic-v1.4.zip`, ~3,3 MB, SHA-256
`362dda135c778292c4caf4a907373d079f9312202f96af5c48409b19f5b3fea0`.

Sin probar: RG real. Riesgo conocido: si el juego llama a
`SteamUserStats.*` o `SteamAPI.RunCallbacks()` sin comprobar el
fallo de Init, Steamworks.NET lanzará InvalidOperationException
gestionada (el stub no puede evitarlo); el siguiente paso sería
parchear el IL o interfaces dummy. También falta confirmar menú,
partida, audio, mando y guardados en Knulli, y ROCKNIX.

## v1.5 (19-12-2026): el juego no acepta el fallo, stub que finge éxito

La v1.4 en la RG real (Knulli Firefly) pasó gráficos, llegó a
`Game Initialize` y murió con:

```
System.Exception: [Steamworks.NET] SteamAPI_Init() failed
  at Ingen.Platforms.Steam.SteamPlatform.Initialize (...)
  at Ingen.IngenGame.StartupInit ()
```

Es decir: el stub funcionaba (Init devolvía NoSteamClient limpio),
pero `SteamPlatform.Initialize` lanza si `SteamAPI.Init()` es false y
nadie lo captura. Había dos vías:

- **A, stub que finge éxito** (elegida). Steamworks.NET usa la flat
  API: tras Init OK, `CSteamAPIContext.Init()` pide pipe/user
  (aborta si el pipe es 0), `SteamInternal_CreateInterface` y cada
  `SteamAPI_ISteamClient_GetISteam*` / `FindOrCreateUserInterface`
  (aborta si cualquiera devuelve NULL, incluido Timeline), y luego
  `CallbackDispatcher.Initialize()` llama a
  `SteamAPI_ManualDispatch_Init`. En cada frame,
  `CallbackDispatcher.RunFrame` llama a `ManualDispatch_RunFrame` y
  entra en bucle mientras `ManualDispatch_GetNextCallback` devuelva
  true. Los punteros de interfaz solo vuelven a entrar en nuestros
  propios símbolos flat `SteamAPI_ISteamX_*`, que los ignoran. Por
  tanto basta: Init OK, pipe/user = 1, interfaces dummy no nulas
  (con vtable de funciones return-zero por si algo nativo las
  desreferencia como objeto C++) y GetNextCallback siempre false.
  Fuentes (web, 19-12-2026):
  https://raw.githubusercontent.com/rlabrecque/Steamworks.NET/master/com.rlabrecque.steamworks.net/Runtime/Steam.cs
  (InitEx y CSteamAPIContext.Init, líneas 102-205 y 757-928) y
  .../Runtime/CallbackDispatcher.cs (Initialize/RunFrame, líneas
  150-166 y 353-443). El mismo patrón "interfaz no-op para lo que el
  emulador no implementa" es el que usa el shim de Goldberg para SDK
  nuevos: https://github.com/bitmap4/goldberg-mac-shim
- **B, parche IL/Harmony sobre la copia del usuario** (descartada por
  ahora): es el patrón Chasm/Celeste y es legal sobre la copia local,
  pero exige empaquetar Mono.Cecil/Harmony, tocar el assembly en cada
  arranque o en el primer arranque, y asumir que `SteamPlatform` no
  hace nada más necesario en `Initialize` (p. ej. registrar callbacks
  de logros o leer idioma). La vía A no toca archivos del juego, es
  reversible quitando el zip y deja el comportamiento de logros/stats
  como no-ops seguros. B queda como siguiente paso si A choca con algo
  que el stub no puede fingir (p. ej. esperar un callback concreto).

Cambios v1.5 en `work/gen-steam-stub.py` (regenera
`work/steam-stub.c`; compilado igual que v1.4:
`clang --target=aarch64-linux-gnu -shared -nostdlib -fPIC -O2
-Wl,-soname,libsteam_api64.so`, sin NEEDED ni glibc mínima; 1.473
símbolos, ninguno perdido respecto a v1.4, 118 añadidos):

- `SteamInternal_SteamAPI_Init`/`InitFlat`/`InitEx`/
  `GameServer_Init_V2` devuelven 0 (OK) y dejan el buffer de error
  vacío. `SteamAPI_Init`/`InitSafe`/`IsSteamRunning` true,
  `GetHSteamPipe`/`GetHSteamUser` = 1,
  `RestartAppIfNecessary` sigue false.
- Objetos dummy: 64 structs con vtable de 128 slots return-zero;
  `CreateInterface`, `FindOrCreate*Interface`, `SteamClient`,
  `SteamGameServerClient`, los 24 `ISteamClient_GetISteam*` (más
  `GetISteamUtils`, que lleva un handle menos) y los accesores
  versionados `SteamAPI_Steam*_vNNN` devuelven dummy según hash del
  nombre de versión. `SteamInternal_ContextInit` ahora sí llama al
  `pFn` del contrato C++ para rellenar el contexto.
- Semántica segura post-Init: `BLoggedOn`, `BIsSubscribed(App)`,
  `BIsAppInstalled`, `RequestCurrentStats`, `SetStat*`,
  `SetAchievement`/`ClearAchievement`/`StoreStats`,
  `SetRichPresence`, `FileWrite`/`FileDelete` e `ISteamInput_Init`
  devuelven true; nube (`IsCloudEnabledForApp`) y overlay
  (`IsOverlayEnabled`) false, para que el juego guarde en local;
  `GetSteamID`/`GetAppOwner` devuelven un SteamID individual válido
  (76561197960265729), `GetPersonaName` "", idioma "english",
  `GetAppID` 2656050, batería 255 (AC), `GetServerRealTime` epoch
  fijo plausible. Getters `const char*` nunca NULL.
- Se añaden símbolos flat de Input/Timeline/Screenshots/Music/
  NetworkingUtils y plumbing de `ISteamClient` como return-zero o
  éxito según el caso, por si el juego los toca.
- Licencia del stub actualizada (`licenses/steam-stub.LICENSE`).

Verificación: `work/test-steam-stub.c` reescrito para reproducir el
orden exacto de Steamworks.NET (InitEx con bloque de versiones →
pipe/user → CreateInterface → los 20 getters de cliente + Utils →
FindOrCreate de NetworkingUtils/Sockets/Messages/Timeline →
accesores versionados → ManualDispatch_Init/RunFrame/
GetNextCallback → llamadas típicas: BLoggedOn, GetSteamID,
RequestCurrentStats, SetAchievement, StoreStats, GetAchievement,
GetStatInt32, persona/idioma, GetAppID, overlay, nube, FileWrite,
SteamInput_Init, IsSteamRunning, RestartAppIfNecessary → Shutdown).
Bajo QEMU aarch64 contra el stub del zip extraído: ALL OK, vtables
dummy desreferenciables. Zip `unzip -t` OK, cero symlinks,
ejecutables dentro del zip, layout simulado `ports/` con cover en
`./knytt-classic/cover.png`, `bash -n` OK, sin logs.

Zip: `knytt-classic-v1.5.zip`, ~3,4 MB, SHA-256
`ba65fb291442b428ec24f8cd74e5d24bc3c8757a3c732f3dcd6f7dd167977fbd`.

Sin probar: RG real. Riesgos: que el juego espere un callback que
nunca llega (p. ej. UserStatsReceived) antes de seguir, que use
SteamInput de verdad para el mando (Init dice true pero no hay
controladores: GetConnectedControllers devuelve 0), o que lea
persona/idioma de Steam para algo visible. Si falla, log completo de
`ports/knytt-classic/log.txt`; el siguiente paso sería la vía B
(parche IL) o fingir el callback concreto que falte.

### v1.6 (19-12-2026): auditoría completa de símbolos Steamworks.NET

La v1.5 murió en la RG dentro de `CSteamAPIContext.Init` con
`EntryPointNotFoundException: SteamAPI_ISteamClient_GetISteamGameSearch`
(log `log-20af1f15.txt`): el SDK del juego aún pide la interfaz
ISteamGameSearch, que upstream Steamworks.NET ya retiró de master, y
nuestro stub no exportaba ese getter. En vez de ir símbolo a símbolo,
auditoría completa:

- Descargado `NativeMethods.cs` upstream actual
  (github.com/rlabrecque/Steamworks.NET, master,
  `com.rlabrecque.steamworks.net/Runtime/autogen/NativeMethods.cs`,
  guardado en `work/NativeMethods.cs`): 935 P/Invoke con EntryPoint
  únicos. Contra el stub v1.5 (1.473 símbolos) faltaban 551.
- `work/gen-steam-stub.py` ahora parsea ese fichero y añade todos los
  entrypoints que falten con semántica dummy segura: return-zero por
  defecto, cadena vacía para los `IntPtr` que en realidad son
  `const char*` (nombres, GetLobbyData, glyphs...), y objeto dummy
  no nulo para los getters `SteamAPI_ISteamClient_GetISteam*`.
- A mano, lo que master ya no trae pero el juego sí: getter
  `GetISteamGameSearch` (dummy) y los 14 métodos flat de
  ISteamGameSearch (return-zero), más getters dummy de
  MusicRemote/AppList/GameCoordinator/TV/NetworkingSockets/
  NetworkingMessages/NetworkingUtils y accesores versionados
  `SteamAPI_SteamGameSearch_vNNN`.
- Resultado: stub con 2.076 símbolos, 603 añadidos respecto a v1.5,
  ninguno perdido, sin NEEDED ni glibc mínima (mismo comando clang
  cross `-nostdlib` de v1.4/v1.5). Auditoría repetida contra el stub
  ya dentro del zip: 0 entrypoints de NativeMethods.cs sin exportar.
- `work/test-steam-stub.c` amplía el contexto con el getter
  GameSearch y muestras de símbolos auditados (UGC, NetworkingSockets,
  Matchmaking, Inventory, SteamNetworkingIdentity, GetLobbyData
  devolviendo cadena vacía). QEMU aarch64 contra el stub extraído del
  zip v1.6: ALL OK.

Zip: `knytt-classic-v1.6.zip`, ~3,5 MB, SHA-256
`f853f8840646781d78f40a114f06ff0bba8fab081649dfc68858d7e69f1e05f0`.
`unzip -t` OK, cero symlinks, sin logs, ejecutables dentro del zip,
layout simulado con cover en `./knytt-classic/cover.png`, `bash -n`
OK, README/port.json/launcher a v1.6 (port.json version=2 de esquema).

Sin probar: RG real. Ya no debería faltar ningún símbolo de
Steamworks.NET; quedan los riesgos de v1.5 (callback esperado que
nunca llega, SteamInput sin controladores, persona/idioma). Si
falla, log completo de `ports/knytt-classic/log.txt`.

### v1.7 (19-12-2026): primer arranque real, botones y saltos

La v1.6 **arrancó en la RG real** de Smok (Knulli Firefly). Reporte:
botones cara al revés (A/B y probablemente X/Y), movimiento un poco a
saltos, música bien.

- Botones: el launcher ahora toma el mapping de PortMaster
  (`$sdl_controllerconfig`, que la v1.6 ni exportaba) y le intercambia
  `a<->b` y `x<->y` con awk antes de exportar
  `SDL_GAMECONTROLLERCONFIG`. Esa variable la leen SDL2 (backend FNA,
  input real) y SDL3 (llamadas directas del juego), así que ambos ven
  el mismo orden Nintendo. Revertible creando
  `knytt-classic/conf/no-swap-buttons`. El mapping resultante se
  loguea en `log.txt`. Probado el awk con un mapping sintético
  (a:b1,b:b0,x:b3,y:b2 -> a:b0,b:b1,x:b2,y:b3).
- Saltos, hipótesis: timestep fijo del juego contra vsync del Mali
  fbdev; si un frame pierde el vsync, FNA3D espera al siguiente y
  duplica frame (salto visible), mientras el audio va por otro hilo y
  suena bien. Cambio seguro: `FNA3D_ENABLE_LATESWAPTEAR=1` (hint que
  FNA3D lee en `FNA3D_Driver_OpenGL.c`, swap interval -1 adaptativo):
  frame tardío se presenta con tearing en vez de duplicarse. Sin
  probar en RG; si hay tearing molesto o no mejora, siguiente paso
  sería medir frame times o probar sin vsync. El letterbox/escalado
  panorámico a 640x480 también puede acentuar la sensación.
- `port.json`: campo `image` estaba vacío pese a llevar cover y
  screenshot; ahora `covers/screenshot` como el resto de ports.
Zip v1.7: `knytt-classic-v1.7.zip`, ~3,5 MB, SHA-256
`bc449b2d522e994bf1a9f2d5ceea20241c2484ede2dba9bba4afc8c1b9f6b613`.
`unzip -t` OK, cero symlinks, sin logs, launcher ejecutable dentro del
zip, cover en raíz y en `./knytt-classic/cover.png`, `bash -n` OK.
Sin probar en RG: botones ya en orden Nintendo y efecto del
late-swap-tear sobre los saltos.
