# Template: the starting project for every example

The project at the end of the lecture *RNS Template in VS Code* (course *Design and Development of
Embedded Software*, PRNS). It is the project from `Materials/LoadRunDebug` (the same files) plus the VS Code settings in
`.vscode`. Every following example on the course starts as a copy of this folder.

| File | What it is |
|---|---|
| `.vscode/tasks.json` | tasks: `make CONFIG=debug` (Ctrl+Shift+B), `make CONFIG=release`, `make clean`, and `RVisio bridge` (`python3 rvsim-gdb.py CODE`, asks for the code) |
| `.vscode/launch.json` | debugging (F5): `build/debug/app.elf`, `gdb-multiarch`, connect to `127.0.0.1:3333`, `load`, `monitor reset` |
| `.vscode/c_cpp_properties.json` | code completion (IntelliSense): compiler, include paths, macro `DEBUG` |
| `startup.s`, `main.c`, `uart/`, `linker.ld` | the same sources as in `Materials/Toolchain` |
| `Makefile` | step 5: configurations debug (`build/debug`) and release (`build/release`) |
| `.gitignore` | `build/`: build outputs are not committed |
| `rvsim-gdb.py` | bridge between GDB (TCP port 3333) and the RVisio page in the browser |

Needed: VS Code with the extension *C/C++* (`ms-vscode.cpptools`), the RISC-V GNU toolchain
(`riscv64-unknown-elf-*`), `make` and `gdb-multiarch`.

## A new example

```
cp -r Template primer1
cd primer1
code .
```

1. Change `main.c`; add new `.o` files to `OBJS` in the `Makefile`.
2. **Ctrl+Shift+B**: build (debug).
3. RVisio: board *PRNS: the build process*, click **GDB server**, then start the bridge with the code from the
   page, either in a terminal: `python3 rvsim-gdb.py CODE`, or from VS Code: **Terminal → Run Task → RVisio bridge**
   (VS Code asks for the code). The bridge keeps running in its own terminal; stop it with Ctrl+C or
   **Terminal → Terminate Task**.
4. Set a breakpoint (click left of a line number or F9), then **F5**: build, load and run to the breakpoint.
   F10 next line, F11 step into, Shift+F5 stop.

If F5 does not work, try the same steps by hand in a terminal: `make`, then `gdb-multiarch build/debug/app.elf`
and the commands from `launch.json`.
