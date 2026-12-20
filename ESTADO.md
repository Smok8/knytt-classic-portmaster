# Estado — Knytt Classic para PortMaster

- **Repo:** `Smok8/knytt-classic-portmaster`
- **Versión:** v1.7 (`knytt-classic-v1.7.zip`, ~3,5 MB,
  SHA-256 `bc449b2d522e994bf1a9f2d5ceea20241c2484ede2dba9bba4afc8c1b9f6b613`).
  El zip lo sube Smok a la release; este repo lleva la documentación.
- **Probado en hardware:** la v1.6 arrancó en RG40XX H real (Knulli):
  música bien, botones cara al revés, movimiento un poco a saltos.
- **Pendiente de confirmación:** botones ya en orden Nintendo y
  efecto del late-swap-tear sobre los saltos en la v1.7.
- **Riesgos conocidos:** callback de Steam que nunca llega (el stub
  finge éxito), SteamInput con 0 controladores, persona/idioma de
  Steam leídos para algo visible. Detalle en
  [COMO-SE-HIZO.md](COMO-SE-HIZO.md).
- **Licencia / BYOF:** juego © Bit Kid/Nifflas, gratis en Steam/GOG
  pero sin permiso de redistribución. Necesita el runtime Mono de
  PortMaster. Cómo aportar los datos: [docs/DATOS-BYOF.md](docs/DATOS-BYOF.md).
- **Qué NO subir a git:** nunca datos del juego (`gamedata/`, depot de
  Steam, instalador de GOG), ni assets, ni binarios del juego. Solo
  lanzador, stub de Steam propio, parches y documentación.

Regla de la casa: no publicar release ni post sin confirmación
expresa de que esa versión está probada en hardware.
