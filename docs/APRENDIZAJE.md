# 🧠 Aprendizaje que deja este port

Para futuros ports FNA/.NET y en general (detalle y pruebas en
[COMO-SE-HIZO.md](../COMO-SE-HIZO.md)):

1. **El juego puede llamar a SDL3 por su cuenta.** Forzar
   `FNA_PLATFORM_BACKEND=SDL2` no basta si el propio juego pide
   `libSDL3.so.0` antes que FNA (v1.1). Revisar los P/Invoke y las
   DLL gestionadas que trae el juego, no solo el motor.
2. **Interposición de símbolos SDL2/SDL3.** Si libSDL3 carga antes que
   FNA3D, sus llamadas `SDL_*` se enlazan a SDL3 y devuelven NULL
   (v1.2). Arreglo: compilar contra SDL2 y reenlazar con
   `--wrap=SDL_*` + shim que reenvía al SDL2 real del firmware (v1.3).
3. **SDL3 no tiene driver fbdev/Mali.** En H700/Knulli sin DRM/KMS, el
   vídeo tiene que ir por SDL2 del firmware (driver Mali); SDL3 solo
   para las llamadas directas del juego. En ROCKNIX, kmsdrm.
4. **Stub de Steam: fingir éxito, no fallo.** Devolver
   `NoSteamClient` no sirve si el juego no captura la excepción
   (v1.4). Init OK, pipe/user e interfaces dummy no nulas, nube y
   overlay a false para guardar en local (v1.5).
5. **Auditar símbolos en bloque, no de uno en uno.** Contra los 935
   P/Invoke de `NativeMethods.cs` de Steamworks.NET faltaban 603
   símbolos (incluida ISteamGameSearch, retirada de upstream pero
   presente en el SDK del juego). Generador + auditoría repetida
   sobre el stub ya dentro del zip: 0 sin exportar (v1.6).
6. **BYOF cuando es gratis sin redistribución.** Patrón Chasm/Celeste:
   zip con lanzador y librerías, extracción del instalador GOG en el
   primer arranque, `bind_directories` para guardados dentro del
   port, instrucciones claras de Steam depot/GOG
   ([DATOS-BYOF.md](DATOS-BYOF.md)).
7. **Cero symlinks en el zip.** `/userdata` es exFAT: un symlink se
   extrae como fichero de texto y rompe el loader. Librerías con su
   nombre SONAME como fichero real.
8. **Botones Nintendo de la RG.** Intercambiar A↔B y X↔Y en el
   mapping SDL del launcher (`$sdl_controllerconfig`), reversible con
   `conf/no-swap-buttons`; lo leen SDL2 y SDL3 a la vez (v1.7).
9. **Saltos por vsync con timestep fijo.** Hipótesis: frame tardío
   duplicado. `FNA3D_ENABLE_LATESWAPTEAR=1` presenta con tearing en
   vez de duplicar; si no mejora, medir frame times antes de tocar
   más (v1.7, pendiente de veredicto).
10. **Declarar lo no probado.** Sin archivos del juego no se pudo
    probar menú/partida/mando al principio; cada versión declara qué
    verificó QEMU/Xvfb y qué solo puede decir la consola real.
