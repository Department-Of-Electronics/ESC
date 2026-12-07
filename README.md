# ESC: Design and Development of Embedded Software

Course materials for *Design and Development of Embedded Software* (19E043RNS, PRNS), Department of
Electronics. The repository holds the code used in the lectures: every lecture has its own directory in
`Materials/`, with the project exactly as it is used on the slides.

The examples run on the SoC (system on chip) of the RVisio simulator at [rvisio.com](https://rvisio.com),
board *PRNS: the build process*: a RISC-V processor (RV32IM), Flash 64 KB, SRAM 64 KB and a UART.

## Where is what

| Directory | Lecture | What it contains |
|---|---|---|
| [`Materials/Toolchain`](Materials/Toolchain) | The build process (Toolchain) | the sources (`startup.s`, `main.c`, `uart/`, `linker.ld`) and the `Makefile` from the lecture (step 4, pattern rules): `make` builds `build/app.elf` |
| [`Materials/LoadRunDebug`](Materials/LoadRunDebug) | Load, Run and Debug | the same sources, the `Makefile` with two configurations (step 5): debug with debug symbols (`build/debug`) and release (`build/release`), the bridge `rvsim-gdb.py` that connects GDB to RVisio, and `.gitignore` |
| [`Materials/Template`](Materials/Template) | Template in VS Code | everything from LoadRunDebug plus the VS Code settings (`.vscode/`: build, debug with F5, code completion); **the starting point for every following example** |

The lectures follow this order, and each directory continues where the previous one stopped:
Toolchain → LoadRunDebug → Template. Every directory has its own `README.md` with the commands for that
lecture.

## Getting started

Clone the repository once and pull the new materials before each lecture:

```
git clone https://github.com/Department-Of-Electronics/ESC.git
cd ESC
git pull
```

Needed on Linux (Ubuntu):

| Tool | Used for |
|---|---|
| `riscv64-unknown-elf-gcc`, `-as`, `-ld`, `-objcopy`, `-size` | RISC-V GNU toolchain: compiling, linking, binary image |
| `make` | building with the `Makefile` |
| `gdb-multiarch` | debugging (connects to RVisio through `rvsim-gdb.py`) |
| `python3` | runs the bridge `rvsim-gdb.py` |
| VS Code with the extension *C/C++* (`ms-vscode.cpptools`) | editing, building and debugging from the editor (Template) |

## A new example

Every example from the lecture *Template in VS Code* on starts as a copy of `Materials/Template`:

```
cp -r Materials/Template primer1
cd primer1
code .
```

Build with **Ctrl+Shift+B**, debug with **F5** (see [`Materials/Template/README.md`](Materials/Template/README.md)).
Work in your own copy: the directories in `Materials/` stay unchanged, so `git pull` always brings the new
materials without conflicts.
