# 🍃 Knytt Classic para PortMaster

Port **BYOF** (*bring your own files*) de **Knytt Classic** —la
reconstrucción de Bit Kid del clásico de exploración de Nifflas— para
consolas portátiles Linux tipo **RG40XX H** (aarch64, 640×480,
Knulli/ROCKNIX), vía PortMaster.

Eres un pequeño knytt que despierta en un mundo enorme y silencioso.
Sin combates y sin prisas: explorar, trepar, saltar y descubrir más de
**1.500 pantallas** conectadas, con modos extra como UltraTough y
Knytt XH y una banda sonora ambiental preciosa.

> ⚠️ **El juego no va incluido.** Knytt Classic es gratuito en Steam y
> GOG, pero sigue teniendo copyright de Bit Kid/Nifflas y no hay
> permiso de redistribución. Este repo y el zip del port llevan solo
> el lanzador, las librerías nativas aarch64 y la documentación: cada
> uno aporta su copia gratuita. Nunca subas datos del juego a este
> repo (ver [`.gitignore`](.gitignore) y
> [`docs/LICENCIAS-Y-BYOF.md`](docs/LICENCIAS-Y-BYOF.md)).

![Knytt Classic](screenshots/cover.png)

| | | |
|---|---|---|
| ![Captura oficial de Knytt Classic](screenshots/screenshot-1.png) | ![Captura oficial de Knytt Classic](screenshots/screenshot-2.png) | ![Captura oficial de Knytt Classic](screenshots/screenshot-3.png) |

*Capturas oficiales de la ficha de GOG (© Bit Kid / Nifflas), a
título ilustrativo; en consola se ve panorámico con letterbox en
640×480.*

## 📦 Estado

- **Versión del port: v1.7** (`knytt-classic-v1.7.zip`, ~3,5 MB,
  SHA-256 `bc449b2d522e994bf1a9f2d5ceea20241c2484ede2dba9bba4afc8c1b9f6b613`).
- La **v1.6 arrancó en RG40XX H real** (Knulli): música bien, pero
  botones cara al revés y movimiento un poco a saltos.
- La **v1.7** intercambia A↔B y X↔Y en el mapping SDL (layout
  Nintendo de la consola) y activa `FNA3D_ENABLE_LATESWAPTEAR=1`
  contra los saltos. **Probada en consola y funciona**
  (confirmado por Smok el 2026-12-20).
- Publicado en el canal [@smok008](https://t.me/smok008) (posts
  395–397); el zip lo sube Smok a la release de este repo.

El historial completo de fallos v1 → v1.7 (SDL3 directo del juego,
interposición de símbolos SDL2/SDL3, stub de Steamworks auditado
símbolo a símbolo…) está en
[**COMO-SE-HIZO.md**](COMO-SE-HIZO.md), y el resumen de estado en
[**ESTADO.md**](ESTADO.md).

## 🎮 Instalación

1. Copia `knytt-classic-v1.7.zip` a la carpeta `autoinstall` de
   PortMaster (Knulli: `/userdata/roms/ports/autoinstall`,
   ROCKNIX: `/roms/ports/autoinstall`) y abre PortMaster: se instala
   solo y aparece en la lista de ports.
2. Descarga **Knytt Classic gratis** en GOG o Steam:
   - GOG: https://www.gog.com/en/game/knytt_classic (instalador Linux)
   - Steam: https://store.steampowered.com/app/2656050/Knytt_Classic/
3. Copia en `ports/knytt-classic/gamedata/` una de estas dos cosas:
   - el instalador Linux de GOG (`knytt_classic_*.sh`) tal cual —el
     primer arranque lo extrae solo—, o
   - todos los archivos del juego ya instalados (Steam/GOG Linux),
     sueltos, sin carpeta intermedia. Verás un `Knytt Classic.exe`:
     es normal, es el juego en formato .NET y lo ejecuta Mono.
4. Lanza **Knytt Classic** desde Ports. Necesita el runtime Mono de
   PortMaster, que se descarga desde el propio PortMaster si falta.

### Bajar los datos desde Steam (sin instalar el juego)

1. Añade **Knytt Classic** gratis a tu biblioteca de Steam.
2. Con Steam abierto, pulsa **Win+R**, escribe `steam://open/console`
   y Enter: se abre la consola oculta de Steam.
3. Escribe `download_depot 2656050 2656053` y espera a que termine
   (no muestra barra de progreso).
4. Los archivos quedan en
   `Steam\steamapps\content\app_2656050\depot_2656053\`. Copia **todo
   su contenido** dentro de `ports/knytt-classic/gamedata/`.

## 🕹️ Controles

Mando nativo del juego, remapeable en sus opciones. En la RG los
botones cara van en layout Nintendo (B al sur, X/Y intercambiados
respecto a Xbox); desde la v1.7 el port intercambia A↔B y X↔Y en el
mapping SDL para que la **A física confirme/salte** y la **B física
vuelva**, como marcan los rótulos de la consola.

- **Cruceta / stick izquierdo:** moverse y navegar menús.
- **A:** confirmar / saltar.
- **B:** volver.
- **Select+Start:** salir del port (gptokeyb).

Si tu mando es tipo Xbox o ya te iba bien sin intercambio, crea el
fichero vacío `knytt-classic/conf/no-swap-buttons` para revertirlo.

Vista panorámica con letterbox en 640×480; en las opciones del juego
puedes ajustar aspecto y filtros.

## 🔧 Notas técnicas

- El juego llama a **SDL3 directamente** (p. ej. `SDL_GetPlatform`),
  así que el port lleva `libSDL3.so.0` aarch64 propio; pero el vídeo
  va por el **backend SDL2 de FNA** (`FNA_PLATFORM_BACKEND=SDL2`) con
  el SDL2 del firmware (driver Mali en Knulli/H700, kmsdrm en
  ROCKNIX), porque SDL3 no tiene driver fbdev/Mali y el H700 no
  expone DRM/KMS.
- FNA3D/FAudio van compilados contra SDL2 y **reenlazados con
  `--wrap=SDL_*`** para que libSDL3 no les robe los símbolos por
  interposición (el fallo de la v1.2).
- Stub de Steamworks propio que finge éxito sin cliente Steam,
  **auditado contra los 935 P/Invoke de `NativeMethods.cs`** de
  Steamworks.NET (2.076 símbolos exportados). Logros/stats aceptan
  escrituras pero no se guardan en Steam; nube y overlay quedan
  desactivados para que el juego guarde en local.
- Shim de compatibilidad glibc < 2.38 con los thunks SDL2, Theorafile
  y licencias, todo en `knytt-classic/libs.aarch64/`. **Cero
  symlinks** en el zip: `/userdata` es exFAT y un symlink se extrae
  como fichero de texto.
- Se conserva el `FNA.dll` que trae tu copia del juego y corre sobre
  el runtime **Mono 6.12** de PortMaster.
- Guardados y configuración dentro del port:
  `knytt-classic/savedata/` y `knytt-classic/conf/`.
- Si falla, manda el `log.txt` de `ports/knytt-classic/` y tu
  firmware.

## 📚 Documentación

- [**COMO-SE-HIZO.md**](COMO-SE-HIZO.md) — el cómo se hizo completo y
  reproducible: licencia y patrón BYOF, build de librerías nativas,
  launcher, empaquetado, verificación y el historial v1 → v1.7 con
  cada fallo real y su arreglo.
- [**BUILD.md**](BUILD.md) — resumen de compilación y empaquetado.
- [**ESTADO.md**](ESTADO.md) — estado, pendientes y qué no subir.
- [**RELEASE.md**](RELEASE.md) — texto listo para la release v1.7.
- [**docs/APRENDIZAJE.md**](docs/APRENDIZAJE.md) — lecciones que este
  port deja para futuros ports FNA/SDL3/Steamworks.
- [**docs/DATOS-BYOF.md**](docs/DATOS-BYOF.md) — cómo sacar los datos
  del juego de Steam (depot) o GOG y qué copiar a `gamedata/`.
- [**docs/LICENCIAS-Y-BYOF.md**](docs/LICENCIAS-Y-BYOF.md) — por qué
  BYOF y qué no se redistribuye.
- [**docs/LECCIONES-REPOS.md**](docs/LECCIONES-REPOS.md) y
  [**docs/APRENDIZAJE-REPOS.md**](docs/APRENDIZAJE-REPOS.md) —
  lecciones comunes de los repos de ports de Smok.

## ⚖️ Licencia

El juego es © Bit Kid / Nifflas: gratuito, sin permiso de
redistribución; por eso es BYOF. El lanzador, el stub de Steam y la
documentación de este repo son trabajo de Smok sin ánimo de lucro,
con crédito a los autores originales. Las librerías empaquetadas en
el zip (FNA, FNA3D, FAudio, Theorafile, SDL3, Mono) llevan sus
licencias dentro del propio paquete, en `knytt-classic/licenses/`.
