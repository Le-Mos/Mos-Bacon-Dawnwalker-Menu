[README.md](https://github.com/user-attachments/files/36391886/README.md)
# Mos-Bacon-Dawnwalker-Menu# Mos' Dawnwalker Menu

An in-game menu for **The Blood of Dawnwalker**, in the bacon look. It is a modified version of
[Pausewand](https://github.com/EstaxNet/Pausewand) 0.4.0.

![The menu](Preview.png)

## Install

1. Get Ultimate ASI Loader (x64), rename its `dinput8.dll` to `winmm.dll`, and put it in
   `The Blood of Dawnwalker\Dawnwalker\Binaries\Win64\`.
2. Copy the contents of the release zip's `Dawnwalker\Binaries\Win64\` folder there too: `MosDawn.asi`,
   `MosDawn.pak` and the `MosDawn` folder.
3. Start the game. Press **Insert** to open or close the menu.

## Build

Needs Visual Studio 2022 Build Tools (the C++ workload) and Git. Run `Build.cmd`. It builds `MosDawn.asi`, `pwfs.exe`
(the pak tool) and `host_d3d12.exe` (a preview of the menu outside the game) into `build\Release`. CMake downloads
Dear ImGui, Zydis, stb and bcdec while it configures.

The names, file names and colours are in `source/src/core/brand.hpp`.

`MosDawn.pak` is not in this repository. It holds Pausewand's own game support for Dawnwalker
(`unreal_values.dll` and the sealed `Dawnwalker.pwpack` from "Pausewand Dawnwalker 1.3.0", unchanged), plus the fonts
and the bacon logo and artwork. Take it from a release.

## License

The source is under the Mozilla Public License 2.0 (`LICENSE`), as Pausewand's is. See `source/NOTICE.md` for what
changed from Pausewand, and `source/THIRD-PARTY-NOTICES.md` for the third-party code (MIT) and fonts (SIL OFL 1.1).
