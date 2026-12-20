# 🛠️ Build — Knytt Classic para PortMaster

La receta reproducible completa está en
[**COMO-SE-HIZO.md**](COMO-SE-HIZO.md): fuente y hash, entorno,
dependencias, compilación cruzada aarch64, parches, empaquetado y
verificación, con el historial de fallos v1 → v1.7. Este BUILD.md es
el resumen; no inventar comandos que no estén en el COMO-SE-HIZO: si
falta un paso exacto, está declarado como hueco allí.

## Resumen del enfoque

1. **BYOF**: el juego (© Bit Kid/Nifflas, gratis sin redistribución)
   lo aporta cada usuario desde Steam/GOG; el zip lleva lanzador,
   librerías nativas aarch64 y metadatos. Ver
   [docs/DATOS-BYOF.md](docs/DATOS-BYOF.md).
2. **FNA sobre Mono**: assemblies .NET sobre el runtime
   `mono-6.12.0.122-aarch64` de PortMaster; se conserva el `FNA.dll`
   de la copia del usuario y se sustituyen solo las nativas
   (FNA3D/FAudio/Theorafile) por builds aarch64.
3. **SDL3 propio + backend SDL2**: el juego llama a SDL3 directamente,
   así que va `libSDL3.so.0` aarch64 en el paquete; el vídeo va por
   el backend SDL2 de FNA con el SDL2 del firmware (Mali fbdev en
   Knulli/H700, kmsdrm en ROCKNIX), porque SDL3 no tiene driver
   fbdev/Mali y el H700 no expone DRM/KMS.
4. **Anti-interposición**: FNA3D/FAudio compilados contra SDL2 y
   reenlazados con `--wrap=SDL_*` + shim, para que libSDL3 no les
   robe los símbolos `SDL_*`.
5. **Stub de Steamworks propio** que finge éxito sin cliente Steam,
   auditado contra los 935 P/Invoke de `NativeMethods.cs`
   (Steamworks.NET): 2.076 símbolos exportados.
6. **Shim glibc < 2.38** para los símbolos `__isoc23_*` que pide el
   SDL3 compilado con headers nuevos.

## Orden general de la casa

1. Compilar primero x86_64 y probar a 640×480 (Xvfb/llvmpipe) cuando
   el juego lo permite; cruzar a aarch64 y probar el binario ARM con
   QEMU si aplica.
2. Empaquetar PortMaster: layout `ports/<nombre>/` sin duplicar ruta,
   cover/screenshot PNG 640×480 en raíz y dentro de la carpeta,
   `gameinfo.xml` → `./<carpeta>/cover.png`, **cero symlinks** (exFAT),
   librerías en `libs.aarch64/` con licencias y nombre SONAME como
   fichero real, `chmod +x` en binarios/lanzador.
3. `port.json`: `version` es la versión del **esquema** PortMaster, no
   la del port (en los repos de Smok se fija a 4; el zip v1.7 de este
   port salió con `version: 2` de esquema, válido pero distinto de la
   convención actual: anotado para la próxima versión). La versión
   del port va en el nombre del zip y el README.
4. Verificar: `unzip -t`, `bash -n` en lanzadores, bits ejecutables,
   GLIBC/GLIBCXX máximos, auditoría DT_NEEDED/símbolos, SHA-256 final.
5. La consola real es la última palabra: declarar siempre qué queda
   sin probar en hardware (ver [ESTADO.md](ESTADO.md)).

Lecciones comunes: [docs/LECCIONES-REPOS.md](docs/LECCIONES-REPOS.md)
y [docs/APRENDIZAJE.md](docs/APRENDIZAJE.md).
