**Development Setup**
* download `Build Tools for Visual Studio 2022` from https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2022
* download `clang-format.exe` from https://llvm.org/builds/ and add it to your PATH
* you should now be able to execute the make commands defined in `project/Makefile` via `x64 Native Tools Command Prompt for VS 2022`

## Ubuntu

The native build requires a C compiler, Make, pkg-config, SDL2, and SDL2_mixer
(Ubuntu packages `build-essential`, `pkg-config`, `libsdl2-dev`, and
`libsdl2-mixer-dev`). Running the game requires OpenGL 3.3 core support.

From the repository root:

```sh
make -C project linux-build
make -C project linux-run
```

You can also run `./mygame` from `project/` after building. The game resolves
its configuration, shaders, and assets from that working directory.
