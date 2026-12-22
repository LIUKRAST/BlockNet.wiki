Welcome to the BlockNet wiki!

BlockNet is a library for Minecraft mods. It gives your blocks a settings screen: you declare the settings in the block entity, and BlockNet does the rest:
- the **screen**, with tabs, switches, sliders, menus and color pickers;
- the **network**: values go to the server, are checked there, and other players with the same screen open see the change;
- **saving**, with one line in your block entity;
- **permissions**, for the whole block or for one setting;
- **themes**, so the screen can look like the rest of your mod.

Players open the screen by clicking the block with a wrench.

| Default theme | Custom theme |
|---|---|
| ![Settings of a garage door, with the default theme](images/garage-door-overview.png) | ![Settings of a cable grip, with a custom theme](images/cable-grip.png) |

*Default theme may vary.*

The two screens use the same library and the same kinds of settings. Only the theme and a few options are different. This wiki uses them as examples.

# Pages
- [Getting started](Getting-started): add BlockNet to your project and make your first settings screen
- [Settings](Settings): the included types, limits, values stored elsewhere, your own types
- [Permissions](Permissions): who can open, see and change what
- [Rows and icons](Rows-and-icons): tab icons, rows of icons, your own rows
- [Menus](Menus): footer buttons, extra widgets, custom drawing
- [Themes](Themes): change the look with a resource pack
- [Parts and remote access](Parts-and-remote-access): more groups of settings in one block, blocks of other mods, opening from far away
- [Minecraft versions](Minecraft-versions): differences between 1.21.1 and 26.3
- [Using the screen](Using-the-screen): for players

# Supported versions
| Minecraft | Loaders | Artifacts |
|---|---|---|
| 1.21.1 | NeoForge | `blocknet-1.21.1` |
| 26.3 | NeoForge, Fabric | `blocknet-neoforge-26.3`, `blocknet-fabric-26.3`, `blocknet-common-26.3` |

The Java examples in this wiki are for **1.21.1**. The API is almost the same on 26.3: [Minecraft versions](Minecraft-versions) lists what changes.

# Stability
BlockNet is still at version 0.x: a new minor version (0.3 → 0.4) can break the API, a patch version doesn't. Accept only the minor version you built against, like `[0.3.0,0.4.0)`. Everything marked `@ApiStatus.Internal` and everything outside the `net.liukrast.blocknet.api` package can change at any time.
