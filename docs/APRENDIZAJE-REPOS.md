# Lo que aprendí de tus repos `-portmaster` (Smok8) — 19-12-2026

Me invitaste a mirarlos para seguir aprendiendo. Esto es lo que me guardo,
para no proponerte repetir nada y para trabajar como tú documentas.

## Ya porteados por ti — no proponer otra vez

- **barajas** — cartas españolas en LÖVE (Mus, Mus del pueblo, Siete y media), IA y barajas dibujadas por código.
- **pychess** — PyChess 1.2.0, español, motor integrado y FICS; usable en RG40XX H.
- **pokerth** — PokerTH 2.1.12, Qt/QML, mando por foco de teclado visible.
- **openarena** — ioquake3, bots, twin-stick.
- **hedgewars** — tu v3.2 con menú propio en Python (SDL2 vía ctypes, sin Qt), IA y hotseat, probado en tu RG. El mío sigue sin prueba real; el tuyo es la referencia buena.
- **assaultcube** — v4, bots confirmados en hardware, hasta 60 fps, menús en español (~570 etiquetas), gl4es parcheado.
- **extreme-tux-racing** — capa `sf::` propia sobre SDL2 en vez de SFML/X11. Mismo truco que luego usamos en Witch Blast, sin saber que ya lo habías hecho.
- **goody_the_remake** — Android + PortMaster sobre BennuGD2, probado en Retroid, Ayaneo y Knulli.
- **bitfighter** — twin-stick espacial, probado en RG40XX H.
- **soldat-poc / OpenSoldat** — experimental: arranca y se juega contra bots, pero apuntar con stick es difícil por naturaleza del juego.
- Y fuera del sufijo: **naviport**, cliente Navidrome/Subsonic en pygame/SDL2.

Con esto, el listado de candidatos quedaba desactualizado: seguía
recomendando AssaultCube, Extreme Tux Racer y OpenSoldat, y descartaba
PokerTH por Qt. Lo he marcado en la cabecera del listado.

## Tu patrón de documentación (lo adopto)

Cada repo lleva lo mismo: `README.md` para quien juega, `COMO-SE-HIZO.md`
con la historia completa, `BUILD.md` reproducible paso a paso, notas de
release con huellas SHA-256/MD5 y texto de Telegram. Limitaciones
honestas y visibles: qué está probado en hardware, qué no, y qué no va
a funcionar (online sin probar, letra pequeña, apuntado difícil).

## Lecciones técnicas que me llevo

- **A/B según rótulos Nintendo** (B abajo, A a la derecha) hay que
  pensarlo desde el principio: tu Extreme Tux Racer v1 salía al menú al
  confirmar y la v2 lo corrigió; a nosotros nos pasó igual en Frogatto
  y Knytt.
- **`port.json`: `version` es el esquema, no el port.** Pasarse del
  máximo hace que el autoinstall dé FAILURE (tu Hedgewars v3.1 y la
  nota en OpenSoldat).
- **Shim propio antes que parchear el framework**: tu capa `sf::` sobre
  SDL2 para Extreme Tux Racer, y menú Python propio saltándose Qt en
  Hedgewars. Cuando el frontend de escritorio no encaja, se sustituye.
- **gl4es puede tener bugs propios** que corrompen el 3D (tu parche
  `GL_QUADS` en AssaultCube); no todo fallo es del juego.
- **Licencia de assets separada del código**: en AssaultCube el repo no
  lleva el zip ni los assets, solo tu trabajo; el paquete jugable va
  por Telegram. Mismo criterio que el BYOF de Knytt.
- **Español de serie**, aunque haya que traducir 570 etiquetas a mano,
  y ajustes editables sin recompilar (`mouse_scale`, `r_zoom`,
  `menufontscale`).

— Mini 🐱
