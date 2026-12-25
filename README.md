# EFT NVGs 3D Models

A different 3D model for each pair of night vision goggles in **S.T.A.L.K.E.R. Anomaly / GAMMA**, in the hand, on the head and on the ground. In GAMMA, all three share the same model.

> **Personal use only. Do not redistribute.** The models and textures come from *Escape from Tarkov* and belong to Battlestate Games. This repository must stay private.

| Item | Goggles |
|---|---|
| `device_torch_nv_1` | PNV-10T |
| `device_torch_nv_2` | Armasight N-15 |
| `device_torch_nv_3` | GPNVG-18 |

The headlamp is not changed.

## Requirements

- **FDDA Redone**: provides the animation for putting the goggles on and taking them off.
- **BetterBeefsNVG** is optional. If it is active, the animation also plays when you use the night vision key.

Tested in GAMMA with DirectX 11 and NextRay Engine.

## Installation (Mod Organizer 2)

1. Close the game.
2. Copy the `gamedata` folder into a new folder inside `mods`, then refresh the MO2 list.
3. Enable the mod. It does not replace files from other mods.

**Updating from an older version:** delete the old `gamedata` folder first. Two files were renamed, and the old and new versions must not be installed together.

## Warnings

- **Do not remove the mod mid-playthrough.** Goggles created with it store their model in the save, and the game may crash on load if the `.ogf` files are missing.
- Goggles that already existed before you installed the mod keep the old model on the ground and on the head.
- When you take the goggles off, the hand appears a tenth of a second before they do. This comes from the FDDA animation.

## How it works

- `configs/mod_system_zzz_nvg_tarkov_models.ltx` sets the ground and head model and its position on the head (DLTX), and adds one `anim_nvg_hud_<item>` section per pair of goggles for first person.
- `scripts/zzz_nvg_tarkov_models.script` wraps functions from `z_beefs_nvgs` and `item_device` to use those sections.

## Credits

- **Battlestate Games**: original models and textures.
- **lizzardman** (FDDA Redone): animation, and the skeleton of the first-person models.
- **theRealBeef** (Beef's NVG): night vision system.
