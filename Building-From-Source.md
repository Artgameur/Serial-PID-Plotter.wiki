# Building From Source

The app is written in C11 with [LVGL](https://lvgl.io) 9.6 (a git submodule) and built with CMake.

## Windows

Prerequisites:

- CMake 3.20 or newer
- GCC / MinGW with Make, for example [w64devkit](https://github.com/skeeto/w64devkit) in `C:\w64devkit`
- Git

```bat
git clone --recurse-submodules https://github.com/Artgameur/Serial-PID-Plotter.git
cd Serial-PID-Plotter
set PATH=C:\w64devkit\bin;%PATH%
cmake --preset windows-gcc-release
cmake --build cmake-build-release --target serial_dashboard
```

The app is `cmake-build-release\Serial_PID_Plotter.exe`. Other presets: `windows-gcc` (Debug, in
`cmake-build`) and `windows-gcc-profile` (Release with profiling).

In VS Code: the CMake Tools extension, with one of these presets.

The [command line tool](Command-Line-Tool): `agent\build_cli.bat` (output in `agent\dist`).

If you cloned without `--recurse-submodules`, run `git submodule update --init` to get LVGL.

## Tests

`serial_dashboard_tests` tests the engine without the UI: conditions, the end of a recorded test, CSV
export / import, plateau detection, the serial line parser, the settings file.

```bat
cmake --build cmake-build-release --target serial_dashboard_tests
cmake-build-release\serial_dashboard_tests.exe
```

Exit code 0 when all pass (or `ctest --test-dir cmake-build-release`).

## Profiling build

`windows-gcc-profile` (CMake option `SD_PROFILE`) writes, once per second, the time spent per stage
(serial acquisition, queue, parsing, recording, chart preparation, LVGL rendering...), CPU, memory and
per-port counters to a CSV file. It can also simulate serial ports. The environment variables are
listed in `Inc/profile.h`.

## macOS and Linux (not tested)

The app also builds there, with SDL2 for the window. **Not tested yet:** on Linux it was only built
and run in WSL (the tests pass and the window opens), never on a Linux desktop or with a serial
device; macOS has never been built.

```sh
# macOS (Homebrew)
brew install cmake sdl2 python
# Debian / Ubuntu
sudo apt install build-essential cmake python3 libsdl2-dev

git clone --recurse-submodules https://github.com/Artgameur/Serial-PID-Plotter.git
cd Serial-PID-Plotter
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --target serial_dashboard serial_dashboard_tests -j
./build/serial_dashboard_tests
./build/Serial_PID_Plotter
```

- Serial ports: macOS `/dev/cu.*`; Linux `/dev/ttyUSB*`, `ttyACM*`, `ttyAMA*` and real `ttyS*`. On
  Linux, the user must be in the `dialout` (or `uucp`) group.
- File dialogs need `zenity` or `kdialog` on Linux; notifications use `notify-send`.
- Not there yet: the profiling build, the command line tool, the themed window icon and title bar,
  non-standard baud rates on Linux, 1.5 stop bits, mark / space parity on macOS.

## Source layout

- `main.c`: window and LVGL setup, main loop.
- `Src/`, `Inc/`: one `.c` / `.h` pair per module. System calls go through `platform.h`
  (`platform_win.c` / `platform_posix.c`); the window is `app_window.c` (Windows) or
  `app_window_sdl.c`; the serial ports `serial_win.c` / `serial_posix.c` with `serial_common.c`.
- `sources.cmake`: the engine's source list, shared by the app and the command line tool.
- `tests/`: the engine's tests. `agent/`: the command line tool.
