# Release v1.7 — texto listo para pegar

Tag: `v1.7` · Título: `Knytt Classic v1.7 para PortMaster (BYOF)`
Adjunto que sube Smok: `knytt-classic-v1.7.zip`
SHA-256: `bc449b2d522e994bf1a9f2d5ceea20241c2484ede2dba9bba4afc8c1b9f6b613`

---

## 🍃 Knytt Classic v1.7 para PortMaster (BYOF)

El clásico de exploración de Nifflas, rehecho por Bit Kid, en tu
consola portátil: más de 1.500 pantallas, sin combates y sin prisas,
con modos extra como UltraTough y Knytt XH.

La v1.6 ya arrancó en RG40XX H real (Knulli, música bien); la v1.7
corrige los botones cara al layout Nintendo de la consola (A
confirma/salta, B vuelve) y activa late-swap-tear contra los saltos
de movimiento. **Probada en consola y funciona** (confirmado por
Smok el 2026-12-20).

### ⚠️ El juego no va incluido (BYOF)

Es gratis en Steam/GOG, pero © Bit Kid/Nifflas sin permiso de
redistribución. Descarga tu copia gratis y copia los datos a
`ports/knytt-classic/gamedata/`: paso a paso en
[docs/DATOS-BYOF.md](https://github.com/Smok8/knytt-classic-portmaster/blob/main/docs/DATOS-BYOF.md)
(Steam con `download_depot 2656050 2656053`, o instalador Linux de
GOG tal cual).

### Instalación

Copia `knytt-classic-v1.7.zip` en `ports/autoinstall` de la SD, abre
PortMaster y se instala solo. Necesita el runtime Mono de PortMaster
(se descarga si falta) y tus datos del juego en `gamedata/`.

### Controles

Cruceta/stick moverse, A confirmar/saltar, B volver, Select+Start
salir. Revertir el intercambio de botones: fichero vacío
`knytt-classic/conf/no-swap-buttons`.

Cómo se hizo, con cada fallo v1 → v1.7:
[COMO-SE-HIZO.md](https://github.com/Smok8/knytt-classic-portmaster/blob/main/COMO-SE-HIZO.md)

SHA-256 del zip: `bc449b2d522e994bf1a9f2d5ceea20241c2484ede2dba9bba4afc8c1b9f6b613`
