# LoadRunDebug: loading, running and debugging the program

The project at the end of the lecture *Load, Run and Debug* (course *Design and Development of Embedded
Software*, PRNS). The sources are the same as in `Materials/Toolchain`; new are the `Makefile` with two
configurations, debug with debug symbols and release (step 5), and the bridge `rvsim-gdb.py`, which connects GDB to the RVisio simulator.

| File | What it is |
|---|---|
| `startup.s` | first code after reset: stack, `.data` copied from Flash to SRAM, `.bss` cleared, interrupts, call to `main` |
| `main.c` | `main`: UART init, a message (plus `debug build` in the debug configuration), then an endless echo loop |
| `uart/uart.h`, `uart/uart.c` | UART0 driver (registers, `uart_init`, `uart_putc`, `uart_puts`, `uart_getc`) |
| `linker.ld` | linker script: Flash 64 KB at `0x00000000`, SRAM 64 KB at `0x00010000` |
| `Makefile` | step 5: configurations debug (`-O0 -g -DDEBUG`, debug symbols) and release (`-O2`), each in its own directory |
| `.gitignore` | `build/`: build outputs are not committed |
| `rvsim-gdb.py` | bridge between GDB (TCP port 3333 on this computer) and the RVisio page in the browser |

## Build: debug and release

```
make                    # debug:   -O0 -g -DDEBUG  ->  build/debug/app.elf
make CONFIG=release     # release: -O2             ->  build/release/app.elf
make clean              # removes build/ (both configurations)
```

The image for a programmer (only the bytes written to Flash):

```
riscv64-unknown-elf-objcopy -O binary build/debug/app.elf build/debug/app.bin
```

## Run without a debugger

[rvisio.com](https://rvisio.com) → **System on chip (SoC)** → **SoC configuration**: board
*PRNS: the build process*, **Load board**, **Apply** → **BIN** (or **ELF**) → **Run**.
The Console (UART) panel shows `RNS template: UART ready` and `>`.

## Debug with GDB

1. RVisio: board *PRNS: the build process*, then click **GDB server**; the page shows a code (e.g. `7377D5F6`).
2. Terminal 1, the bridge (stays running, stop it with Ctrl+C):
   ```
   python3 rvsim-gdb.py 7377D5F6
   ```
   RVisio shows `bridge connected`.
3. Terminal 2, GDB:
   ```
   gdb-multiarch build/debug/app.elf
   (gdb) target remote :3333
   (gdb) load
   (gdb) monitor reset
   (gdb) tbreak main
   (gdb) continue
   ```
   Then `next`, `step`, `break`, `print`, `info registers`, `x`, `backtrace`.

Debug the debug configuration: with `-O2` the release code no longer follows the source lines.
