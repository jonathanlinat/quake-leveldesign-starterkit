<p align="center"><img src="https://github.com/jonathanlinat/quake-leveldesign-starterkit/assets/14064112/03402bb0-65fe-4b86-a95d-3b92aeb044b7"></p>
<h1 align="center">Quake Level Design Starter Kit</h1>

**Quake Level Design Starter Kit** (**QLDSK**) bundles the tools and resources for making maps for **Quake** and **GoldSrc** engine games into one package, so you can get started in a few clicks.

![qldsk-preview](https://github.com/user-attachments/assets/2ac3a477-f00e-4de9-a5e5-2d572f3cc259)

---

## Releases

| 🚀 Get the Latest Stable Release | 🔔 Get the Latest Unstable (Weekly) Release |
| --- | --- |
| [![Get the Latest Stable Release](https://badgen.net/badge/Stable/QLDSK%20v20260105%20(fd75e71e99)?icon=github)](https://github.com/jonathanlinat/quake-leveldesign-starterkit/releases/latest) | [![Get the Latest Weekly (Unstable) Release](https://badgen.net/github/release/jonathanlinat/quake-leveldesign-starterkit?icon=github&label=Unstable%20(Weekly)&color=orange)](https://github.com/jonathanlinat/quake-leveldesign-starterkit/releases) |

To install and set up the kit, [read the documentation](https://github.com/jonathanlinat/quake-leveldesign-starterkit/wiki).

| 💬 Do You Still Need Support? |
| --- |
| [![Quake Mapping Discord](https://dcbadge.limes.pink/api/server/dh29D3kqrM?style=plastic)](https://discord.gg/dh29D3kqrM) [![TWHL Discord](https://dcbadge.limes.pink/api/server/BXEjbQYdnC?style=plastic)](https://discord.gg/BXEjbQYdnC) |

---

## Features

**QLDSK** includes the following applications, tools and extras.

### Applications

* **TrenchBroom**, Kristian Duske [[GitHub](https://github.com/TrenchBroom/TrenchBroom)] [[Website](http://kristianduske.com/trenchbroom)] [[Discord](https://discord.gg/txsKc3EARW)]
   - A free, open-source, cross-platform level editor for Quake engine games such as Quake and Half-Life. It's known for being easy to use, and its simple and advanced tools let you build complex levels without much difficulty.
* **ericw-tools**, Eric Wasylishen [[GitHub](https://github.com/ericwa/ericw-tools)] [[Documentation](https://ericw-tools.readthedocs.io)]
   - Command-line tools for building Quake and Half-Life levels (maps), descended from Tyrann's original Quake tools. They add advanced lighting features, some borrowed from [q3map2](http://q3map2.robotrenegade.com/), and fix bugs in `qbsp`, the tool that builds the map's block structure.

### Tools

* **Ironwail**, Andrei Drexler [[GitHub](https://github.com/andrei-drexler/ironwail)] [[Twitter](https://twitter.com/andrei_drexler)]
   - A fork of QuakeSpasm, a popular Quake source port, focused on performance and extra features. It uses techniques such as culling, GPU-accelerated lightmap updates and compute shaders, so it can run highly detailed Quake maps at high framerates.
* **Quake CLI Tools**, Joshua Skelton [[GitHub](https://github.com/joshuaskelly/quake-cli-tools)] [[Usage](https://www.youtube.com/watch?v=zJ0RX62VYaA)] [[Website](https://joshua.itch.io/quake-tools)] [[Discord](https://discord.gg/PyqRPNwnk7)]
   - Command-line utilities for creating Quake content. They manage `.pak` and `.wad` files, add and extract files, convert `.bsp` files to `.wad` files, and create `.svg` files from `.bsp` files.
* **goldutil**, Léo Peltier [[GitHub](https://github.com/L-P/goldutil)]
   - Command-line utilities for GoldSrc content creation. They manage `.wad` and `.spr` files, generate entity graphs, and clean up `.map` files to make TrenchBroom workflows smoother.

### Extras

#### Quake

* **Prototype WAD**, Aleksander Marhall [[Slipseer](https://www.slipseer.com/index.php?resources/prototype-wad.263)]
   - 273 textures for prototyping Quake maps, all indexed to Quake's palette. They include checker textures in eight base colours, three shades and four sizes (16x16, 32x32, 64x64 and 128x128), plus solid colour textures, including fullbright and special-purpose ones.
* **Quake Palette**, Spiney [[Quake Wiki](https://quakewiki.org/wiki/Quake_palette)]
   - The original Quake palette in `.lmp`, `.aco`, `.act`, `.ase`, `.pal`, `.png` and `.txt` formats.
* **TrenchBroom Quake Map Source**, Atul Varma [[The Level Design Book](https://book.leveldesignbook.com/appendix/resources/quake)]
   - The original Quake `.map` source files that John Romero released in 2006, converted to a modern format TrenchBroom can open. Their texture references have been fixed to use a repackaged `quake101.wad` file.

#### GoldSrc

* **Digit's Developer Textures**, Digit404 [[GameBanana](https://gamebanana.com/mods/6693)]
   - Simple, unobtrusive developer textures for blocking out scenes, so you don't have to stop and pick textures while you work on layout and structure. Especially suitable for beginners.

---

## License

**Quake Level Design Starter Kit** (**QLDSK**) and its infrastructure are licensed under [CC0 1.0 Universal](LICENSE).

Each tool that **QLDSK** compiles and releases has its own license, independent of **QLDSK**'s. Some tools may not work perfectly in every situation, so use them at your own discretion.
