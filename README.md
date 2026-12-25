# EFT NVGs 3D Models

Un modelo 3D distinto para cada gafa de visión nocturna de **S.T.A.L.K.E.R. Anomaly / GAMMA**, en la mano y en el suelo. En GAMMA, las tres comparten el mismo modelo.

> **Uso personal. No redistribuir.** Los modelos y las texturas vienen de *Escape from Tarkov* y pertenecen a Battlestate Games. Este repositorio debe seguir siendo privado.

| Objeto | Gafas |
|---|---|
| `device_torch_nv_1` | PNV-10T |
| `device_torch_nv_2` | Armasight N-15 |
| `device_torch_nv_3` | GPNVG-18 |

La linterna de cabeza no cambia.

## Requisitos

- **FDDA Redone**: la animación de ponerse y quitarse las gafas es la suya.
- **BetterBeefsNVG** es opcional. Si está activo, la animación también sale al usar la tecla de visión nocturna.

Probado en GAMMA con DirectX 11 y NextRay Engine.

## Instalación (Mod Organizer 2)

1. Cierra el juego.
2. Copia la carpeta `gamedata` dentro de una carpeta nueva en `mods` y actualiza la lista de MO2.
3. Activa el mod. No reemplaza archivos de otros mods.

## Avisos

- **No quites el mod a mitad de partida.** Las gafas creadas con él guardan su modelo en la partida, y el juego puede cerrarse al cargarla si faltan los archivos `.ogf`.
- Las gafas que ya existían antes de instalarlo conservan el modelo antiguo en el suelo.
- Al quitarse las gafas, la mano aparece una décima de segundo antes que ellas. Viene de la animación de FDDA.

## Cómo funciona

- `configs/mod_system_zzz_nvg_modelos_tarkov.ltx` asigna el modelo del suelo (DLTX) y crea una sección `anim_nvg_hud_<objeto>` por gafa para la primera persona.
- `scripts/zzz_nvg_modelos_tarkov.script` envuelve funciones de `z_beefs_nvgs` e `item_device` para usar esas secciones.

## Créditos

- **Battlestate Games**: modelos y texturas originales.
- **lizzardman** (FDDA Redone): animación, y esqueleto de los modelos en primera persona.
- **theRealBeef** (Beef's NVG): sistema de visión nocturna.
