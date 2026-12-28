# Amiga Tutorials

Standalone collection of Commodore Amiga 68000 learning materials, reference code, and starter templates.

Part of the [Amiga Dev Hub](https://ginnov.github.io/littlethings/amiga/index.html).

## Contents

### [`amiga-assembler-class/`](amiga-assembler-class/)
An educational course for high-level-language programmers learning Motorola 68000 assembly on the Amiga, expanding on Paul Overaa's *Total Amiga Assembler* (Bruce Smith Books, 1995; preserved by the [Amiga Source Code Preservation project](https://gitlab.com/amigasourcecodepreservation/total-amiga-assembler)).

- **Book archive:** `total-amiga-assembler-1995-overaa.pdf`, `total-amiga-assembler.epub`, and `total-amiga-assembler.web-edition.epub`
- **[`source/`](amiga-assembler-class/source/)**: Maintained AsciiDoc companion learning path (`modern-learning-path.adoc`)
- **[`sample-code/`](amiga-assembler-class/sample-code/)**: Chapter-by-chapter assembly and C examples, plus vAmiga / FS-UAE debugging labs (`Debugging/`)
- **[`assets/`](amiga-assembler-class/assets/)**: Original book figures (`images/`), editable SVG diagrams (`diagrams/`), and Amiga-native IFF data (`iff/`)
- **[`tools/`](amiga-assembler-class/tools/)**: Python 3 asset converters (`png_to_ilbm.py`, `wav_to_8svx.py`)

See [`amiga-assembler-class/README.md`](amiga-assembler-class/README.md) for attribution and CC BY-SA 4.0 license details covering the preserved book material.

### [`amiga-starter/`](amiga-starter/)
Minimal Amiga m68k `vbcc` / `vasmm68k_mot` Makefile starter project targeting NDK 3.9:

- `Makefile` — builds standalone C (`dos_hello`, `reaction_hello`) and assembly (`asm_sample`) `.exe` binaries
- `src/` — `dos_hello.c`, `reaction_hello.c`, and `asm_sample.s`

## License

Repository code and tooling are covered by the root [MIT License](LICENSE). Preserved *Total Amiga Assembler* book material under `amiga-assembler-class/` remains under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) as noted in [`amiga-assembler-class/README.md`](amiga-assembler-class/README.md).
