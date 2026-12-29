# Amiga Tutorials

Standalone collection of Commodore Amiga 68000 learning materials, Paul Overaa's preserved *Total Amiga Assembler* course and sample code, and an NDK 3.9 C/ASM starter project.

[![Assembler Course](https://img.shields.io/badge/Course-Total%20Amiga%20Assembler-2ea043?style=for-the-badge)](amiga-assembler-class/README.md) [![Starter Project](https://img.shields.io/badge/Template-NDK%203.9%20Starter-0969da?style=for-the-badge)](amiga-starter/) [![ginnov.github.io](https://img.shields.io/badge/Website-ginnov.github.io-6e40c9?style=for-the-badge)](https://ginnov.github.io)

## Contents

- **[`amiga-assembler-class/`](amiga-assembler-class/)** — Course for high-level programmers learning 68000 assembly, built around *Total Amiga Assembler* (1995):
  - Book archive (`total-amiga-assembler-1995-overaa.pdf`, `.epub`, `.web-edition.epub`)
  - [`source/`](amiga-assembler-class/source/) — Maintained AsciiDoc learning path (`modern-learning-path.adoc`)
  - [`sample-code/`](amiga-assembler-class/sample-code/) — Chapter-by-chapter ASM/C examples and vAmiga / FS-UAE debugging labs
  - [`assets/`](amiga-assembler-class/assets/) & [`tools/`](amiga-assembler-class/tools/) — Figures, SVG diagrams, IFF samples, and Python converters
- **[`amiga-starter/`](amiga-starter/)** — Minimal m68k `vbcc` / `vasmm68k_mot` Makefile starter project (`dos_hello.c`, `reaction_hello.c`, `asm_sample.s`).

## Want to explore or build the examples with an agent?

Give this to your coding agent to get the toolchain and sample projects ready locally:

```text
Clone https://github.com/GINNOV/amiga-tutorials, inspect amiga-assembler-class/ and amiga-starter/Makefile, help me set up the Amiga m68k toolchain (vasm/vbcc) to build the examples, and let me know when it's ready.
```

## More in the Amiga Suite

Part of the open-source Amiga tools collection at [ginnov.github.io](https://ginnov.github.io):

| Project | What it does |
| --- | --- |
| [ADFinder](https://github.com/GINNOV/ADFinder) | Finder-style macOS manager for ADF/HDF disks — X-Copy Pro, NDOS trackloaders, DD/HD & RDB partitions, Bootblock Manager & Edit in PixDeluxe |
| [AmigaROMExplorer](https://github.com/GINNOV/AmigaROMExplorer) | macOS Kickstart ROM workbench, custom ROM builder, visual KS 1.3 boot screen editor, split-chip/EPROM prep, Quick Look & MCP server |
| [AuDeluxe](https://github.com/GINNOV/AuDeluxe) | macOS tracker player with ProTracker 2.3D view & Paula scope, IFF 8SVX, ADF audio extractor, WAV export & playable Quick Look |
| [PixDeluxe](https://github.com/GINNOV/PixDeluxe) | macOS Amiga pixel-art editor, IFF/ILBM/PBM viewer, folder browser, batch PNG/JPEG converter & built-in Finder Quick Look |
| [IFFViewer](https://github.com/GINNOV/IFFViewer) | Standalone macOS Finder thumbnails & Spacebar Quick Look previews for Amiga IFF images |
| [AmigaPlayground](https://github.com/GINNOV/AmigaPlayground) | Native macOS 68k assembly IDE with local Apple Silicon MLX AI, `vasm`, ADF export & emulator integration |
| [AmigaLoginScreen](https://github.com/GINNOV/AmigaLoginScreen) | Universal macOS droplet & CLI for classic Kickstart boot screens or pixel art on desktop & macOS 14+ lock screen |
| [send2adf](https://github.com/GINNOV/send2adf) | Lightweight C CLI to package files & folders into bootable 880 KB Amiga ADF disk images |
| [swiftlibIFF](https://github.com/GINNOV/swiftlibIFF) | Memory-safe zero-dependency Swift Package (`CSafeIFF` + `SwiftLibIFF`) for decoding Amiga IFF/ILBM/PBM images |
| [aMiLa](https://github.com/GINNOV/aMiLa) | Amiga 68k AI fine-tuning pipeline, MLX runtime, verified ASM/C dataset corpus & vAmigaWeb MCP server |

## Links & License

- [Amiga Dev Hub](https://ginnov.github.io/littlethings/amiga/index.html) · [LICENSE](LICENSE) (MIT for repository code and tooling; preserved *Total Amiga Assembler* material remains under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) as noted in [`amiga-assembler-class/README.md`](amiga-assembler-class/README.md))
