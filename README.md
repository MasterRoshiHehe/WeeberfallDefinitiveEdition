# Weeberfall Pixel Waifu Renaissance: Definitive Edition

The Weeberfall art for Daggerfall Unity: replacement NPC sprites and portraits (uncensored build, with a censored look available through the mod settings).

This repository is where the mod is updated and worked on. Pre-Nexus builds are released here first; the Nexus release follows once they have settled. A release is built automatically from this repository, so the release always matches the latest push.

## `weeberfall.dfmod` is now mandatory

`weeberfall.dfmod` contains the `.dll` files (for example the censor support) that the broader functions of the mod need. Install it together with the Sprites and Portraits .dfmod files; the mod will not work properly without it. The censored look also needs the Daggerfall.Harmony mod.

## Related projects

| Project | What it does |
|---|---|
| [Weeberfall-NPCFR-jsons](https://github.com/MasterRoshiHehe/Weeberfall-NPCFR-jsons) | The NPC Flat Replacer records that decide which NPC uses which sprite and portrait here, plus the data Conversation Mode reads. Needed to place this art. |
| [WeeberfallSFW](https://github.com/MasterRoshiHehe/WeeberfallSFW) | The safe-for-work art set. |
| [DynamicPortraits](https://github.com/MasterRoshiHehe/DynamicPortraits) | Animated portraits for DFU: moods, reactions, Upper/Lower portraits. |
| [DFU-Conversation-Mode](https://github.com/MasterRoshiHehe/DFU-Conversation-Mode) | Oblivion-style conversations with a lit portrait, NPC personalities and reactions. |
| [DFU-Weeberfall-Dev-Tool](https://github.com/MasterRoshiHehe/DFU-Weeberfall-Dev-Tool) | The editor and packer used to build these .dfmod files without Unity. |

## Requirements

- Daggerfall Unity 1.1.1.
- The NPC Flat Replacer mod and the [Weeberfall NPCFR records](https://github.com/MasterRoshiHehe/Weeberfall-NPCFR-jsons).
- `weeberfall.dfmod` (mandatory, see above) and Daggerfall.Harmony.
- Optional: Dynamic Portraits and Conversation Mode.

## What is in this repository

| Item | Contents |
|---|---|
| `Textures/` | NPC sprites and portrait images (PNG, with their XML scale files) |
| `Sound/` | Portrait sounds |
| `WeeberfallCensor.dll.bytes` | The precompiled censor code |
| `WeeberfallDefinitiveEdition.dfmod.json` | The mod manifest (title, version, file list) |
| `modsettings.json` | The in-game settings (Censor section and others) |

## Install (without Mod Organizer 2)

1. Download the latest release from the Releases page. On Windows it has two .dfmod files (Sprites and Portraits); macOS and Linux come as one zip each.
2. Copy both .dfmod files and `weeberfall.dfmod` into `DaggerfallUnity_Data/StreamingAssets/Mods/`.
3. Install the NPC Flat Replacer mod and the Weeberfall NPCFR records (see that repository's README).
4. Start DFU, open the mod list, enable everything and put Daggerfall.Harmony above the Weeberfall mods.

## Install (Mod Organizer 2)

1. Install each .dfmod as its own MO2 mod, with the file at `DaggerfallUnity_Data/StreamingAssets/Mods/<file>.dfmod` inside the mod folder: Sprites, Portraits and `weeberfall.dfmod`.
2. Install the Weeberfall NPCFR records as another MO2 mod (see that repository's README).
3. Enable all of them in the left pane, then enable the mods in DFU's own mod list on first start.
4. If the mod order matters to you, load Daggerfall.Harmony before the Weeberfall mods.

## Credits

Team Weeberfall. Discord: https://discord.gg/sjggDRc6fY
