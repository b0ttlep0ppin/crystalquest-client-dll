# Crystal Quest client DLL

Source of the `dinput8.dll` that the Crystal Quest patcher installs next to `eqgame.exe` (EverQuest RoF2 client).
It is built from the NMS-Release client source ([tunaria/NMS-Release](https://github.com/tunaria/NMS-Release),
`Release-NMS-Client` @ `6520c883`, imported unmodified as the first commit) with Crystal Quest's changes on top.

What it does for Crystal Quest:

- **Sub jobs.** A character with a sub job is shown to its own client as a Bard, and the DLL fixes the client-side
  gates for that: spell levels across the main and sub job, abilities, the class label (`MAIN/SUB level`), FF job
  names, and a server-sent skill list so nobody sees abilities they don't have.
- **Multiple pets** (`/pets`, `/petcycle`) and server-sent stat labels.
- **Name colors** for companions and Hardcore / Self-Found players.
- **AA window** fixes below level 51.
- Item and spell displays, DPS and other MacroQuest-derived helpers. The automation commands (`/notify`,
  `/itemnotify`, `/windows`, ...), the spawn-revealing map plugin and command parsing are turned off.

## Building

Visual Studio 2022 Build Tools with the C++ workload (toolset v143) and a Windows 10/11 SDK:

```
MSBuild.exe eqgame_dll.sln /t:Build /p:Configuration=Release /p:Platform=Win32 /p:PlatformToolset=v143 /p:WindowsTargetPlatformVersion=10.0.26100.0
```

The output is `Release\dinput8.dll`. Players need the DirectX 9 runtime (`d3dx9_35.dll`), which Microsoft's DirectX
End-User Runtime installs.

## Licenses

- Files derived from MacroQuest carry the **GNU General Public License, version 2** (see each file's header and
  [`COPYING`](COPYING)). The DLL as a whole is distributed under the GPL v2, and this repository is its source.
- The NMS-Release code is under the **MIT License** ([`LICENSE`](LICENSE)).
- The dinput8 wrapper is under the zlib-style license in [`eqgame_dll/License.txt`](eqgame_dll/License.txt).

EverQuest is a registered trademark of Daybreak Game Company LLC. This project is not affiliated with or endorsed by
Daybreak.
