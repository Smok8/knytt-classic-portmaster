# 💾 Datos del juego (BYOF): cómo sacarlos de Steam o GOG

Este port es **BYOF** (*bring your own files*, «trae tus propios
archivos»): el zip y este repo **no incluyen el juego**. Knytt Classic
es gratuito, pero tiene copyright de Bit Kid/Nifflas y no hay permiso
de redistribución, así que cada uno descarga su copia gratis y la
copia a la consola. Aquí está el paso a paso completo.

## Qué necesita el port, en resumen

En la SD, dentro de `ports/knytt-classic/gamedata/`, tiene que quedar
**el contenido del juego ya instalado** (archivos sueltos, sin carpeta
intermedia), o bien el instalador Linux de GOG tal cual. El lanzador
busca el assembly `Knytt Classic.exe` (también acepta
`KnyttClassic.exe`, `Knytt.exe` o el primer `.exe` que no sea
instalador). Ver un `.exe` es normal: es un juego .NET/FNA y lo
ejecuta el runtime Mono de PortMaster, no Windows.

## Opción A: Steam, bajando el depot sin instalar

Sirve si tienes Steam en el PC y quieres los archivos limpios sin
instalar el juego entero en tu biblioteca de juegos instalados.

1. Añade **Knytt Classic** gratis a tu biblioteca:
   https://store.steampowered.com/app/2656050/Knytt_Classic/
   (app `2656050`). Hay que reclamarlo con tu cuenta: la descarga
   anónima no funciona, la cuenta anónima no tiene licencia ni del
   juego gratuito —comprobado con DepotDownloader durante el port—.
2. Con Steam abierto, pulsa **Win+R**, escribe `steam://open/console`
   y Enter. Se abre la consola oculta de Steam.
3. Escribe este comando y espera a que termine (no muestra barra de
   progreso; son unos 76 MB):

   ```
   download_depot 2656050 2656053
   ```

   `2656050` es la app y `2656053` el depot Linux que usa el port.
4. Los archivos quedan en:

   ```
   Steam\steamapps\content\app_2656050\depot_2656053\
   ```

5. Copia **todo el contenido** de esa carpeta (los archivos sueltos,
   sin la carpeta `depot_2656053` por medio) dentro de
   `ports/knytt-classic/gamedata/` en la SD.
6. Lanza **Knytt Classic** desde Ports. El runtime Mono de PortMaster
   se descarga solo si no lo tienes.

### Si ya lo tienes instalado en Steam

También vale copiar el contenido de la carpeta de instalación
(`Steam\steamapps\common\Knytt Classic\`, o donde lo tengas) a
`gamedata/`, igual que en el paso 5. El port conserva el `FNA.dll`
que trae tu copia y sustituye solo las librerías nativas por builds
aarch64; los assemblies de sistema (`System*.dll`, `mscorlib.dll`,
`Mono.*.dll`) se descartan al preparar el entorno, no hace falta que
los borres tú.

## Opción B: GOG, instalador Linux

1. Descarga **Knytt Classic gratis** en GOG:
   https://www.gog.com/en/game/knytt_classic
   (instalador Linux, `knytt_classic_*.sh`).
2. Copia el instalador **tal cual** dentro de
   `ports/knytt-classic/gamedata/`.
3. Lanza el port: el primer arranque lo extrae solo (el instalador
   GOG Linux es un zip con cabecera mojosetup; el lanzador lo
   descomprime y busca el juego en `data/noarch/game`, `data/noarch`,
   `game` o la raíz) y marca `.gog_extracted` para no repetirlo.

Si prefieres, también puedes extraer el instalador en el PC y copiar
el contenido del juego ya extraído a `gamedata/`, como en Steam.

## Qué NO hacer

- **No subas los datos del juego a GitHub, al canal ni a ningún
  sitio**: ni `gamedata/`, ni el depot de Steam, ni el instalador de
  GOG, ni assets sueltos. Gratis no es redistribuible. El
  [`.gitignore`](../.gitignore) de este repo bloquea esas rutas a
  propósito.
- No copies la carpeta contenedora (`depot_2656053\`, `game\`…) dentro
  de `gamedata/`: tienen que ir los archivos sueltos, con
  `Knytt Classic.exe` visible al abrir `gamedata/`.
- No mezcles datos de otra versión/plataforma (p. ej. un depot de
  Windows con DLL nativas x86): el port espera la copia Linux/Steam
  descrita arriba; las nativas las pone él.

## Si no arranca

Revisa `ports/knytt-classic/log.txt` en la SD: el lanzador registra
fecha, firmware, resolución, si encontró el assembly, el mapping de
mando resultante y diagnósticos de librerías. Si pides ayuda, manda
ese log, tu consola y tu firmware —pero nunca tu copia del juego—.
