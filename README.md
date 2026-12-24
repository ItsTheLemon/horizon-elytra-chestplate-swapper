# Elytra Chestplate Swapper for Horizon

Swap between your elytra and chestplate with one key.

This is an unofficial port of the Fabric mod **[Elytra Chestplate Swapper](https://modrinth.com/mod/elytra-chestplate-swapper)** by **Saphjyr** to [Horizon](https://playhorizon.dev), the Rust rewrite of Minecraft: Java Edition. The idea, the design and the original code are theirs. They don't make, endorse or support this port, so please report problems with it [here](https://github.com/ItsTheLemon/horizon-elytra-chestplate-swapper/issues) and not to them.

| The original mod | |
| --- | --- |
| Download (Fabric) | <https://modrinth.com/mod/elytra-chestplate-swapper> |
| Source code | <https://github.com/Saphjyr/ElytraChestplateSwapper2> |

![Elytra on after one press](screenshots/elytra.jpg)

> **Multiplayer:** It moves inventory items for you when you press the key. Some servers don't allow that. Check the rules first.

## What it does

- **One key** puts on the elytra and stows the chestplate, and the other way round.
- **Works everywhere**: while playing, in the inventory, and in the Creative inventory tab.
- **Picks sensibly** when you carry more than one of them.

## How to use it

Press the *Swap elytra* key (default: the grave key, left of 1). Change it under **Options > Controls > Key Binds**.

## Screenshots

All taken in game with this port.

| ![And back to the chestplate](screenshots/chestplate.jpg) |
| --- |
| And back to the chestplate |
| ![It works in the inventory too](screenshots/before.jpg) |
| It works in the inventory too |

## Install

You need **Horizon Nightly 2026-12-24 (`ee172b7`) for Minecraft 26.4.1**. The mod hooks into the game's own code, so each release works on the exact Horizon build it names.

1. Download `elytra_chestplate_swapper-2.1.0.hmod` from the [latest release](https://github.com/ItsTheLemon/horizon-elytra-chestplate-swapper/releases/latest).
2. Put it in the `horizon-native-mods` folder of your instance and turn it on in the Horizon launcher.
3. Start the game. The launcher builds the mod and asks you to allow native code. Native mods run with your user rights, so only allow ones you trust. All the source is here to read.

To build it from this folder: `horizon-launcher native-build path/to/horizon-elytra-chestplate-swapper`

## Credits and licence

- **Elytra Chestplate Swapper** by Saphjyr, CC0-1.0. 
- Horizon port by [ItsTheLemon](https://github.com/ItsTheLemon), written with the help of AI (Claude).

This port is released under **CC0-1.0**, the original's licence: [LICENSE](LICENSE). The icon is cut from a screenshot of this port and isn't the original's logo.

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
