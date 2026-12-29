# openClassicVis

Spectrum analyzer and oscilloscope modeled on a classic 76 x 16 main-window desktop media visualizer as a VST3 plugin. Audio passes through untouched while the editor renders classic spectrum bars and oscilloscope traces.

[Download latest release](https://github.com/alanmarcero/openClassicVis/releases/latest) | [Install with OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager/releases/latest) | [All plugins](https://alanmarcero.com/plugins)

![openClassicVis spectrum analyzer view](docs/screenshots/preview.png)

## Features

- Passes mono or stereo audio through unmodified with zero added latency.
- Left-click the display to cycle modes (Disabled, Spectrum analyzer, Oscilloscope); right-click or press **Visualizer Options & Themes** to open the visualizer menu.
- Spectrum analyzer sums L + R into a 512-sample Hann window (256-sample hop), runs a radix-2 FFT, and maps 75 semitone-spaced bands using `fpow2` warp and 4-point Hermite interpolation.
- Analyzer options include Normal, Fire, or Line coloring, Thick or Thin bands, Show peaks toggle, and 5-step Analyzer falloff and Peaks falloff (Slowest to Fastest).
- Oscilloscope reads the top byte of each 16-bit sample at 75 points across a 576-sample block with Dots, Lines, or Solid trace styles.
- Four refresh rates that draw on every 1st, 2nd, 3rd, or 4th tick of a 70 Hz clock (70, 35, 23.3, and 17.5 fps): Full (70 fps), Half (35 fps, default), Quarter (18 fps), and Eighth (9 fps).
- Load any 24-entry `viscolor.txt` palette or restore default colors, and scale the 76 x 16 pixel buffer by integer zoom from 1x to 10x (default 3x).
- Display mode, coloring, oscilloscope style, band width, peaks, falloff speeds, and refresh rate are host-automatable parameters; custom `viscolor.txt` palettes and zoom scale save with the DAW project.

## Screenshots

Oscilloscope mode (Lines style):

![openClassicVis oscilloscope view](docs/screenshots/oscilloscope.png)

## Installation

Recommended: install and keep the plugin updated with [OpenVST Manager](https://github.com/alanmarcero/alan-m-OpenVSTManager/releases/latest).

Manual install on Windows x64:

1. Download `openClassicVis-VST3-Windows.zip` from the [latest release](https://github.com/alanmarcero/openClassicVis/releases/latest).
2. Extract `openClassicVis.vst3` into `C:\Program Files\Common Files\VST3\`.
3. Rescan VST3 plugins in your DAW.

Standard VST3 folders if installing on other platforms:

| Platform | Format | Default folder |
| --- | --- | --- |
| Windows | VST3 | `C:\Program Files\Common Files\VST3\` |
| macOS | VST3 | `~/Library/Audio/Plug-Ins/VST3/` |
| Linux | VST3 | `~/.vst3/` |

## Formats and platforms

| Platform | CMake target | Prebuilt GitHub release |
| --- | --- | --- |
| Windows x64 | VST3, Standalone | `openClassicVis-VST3-Windows.zip` |
| macOS | VST3, Standalone | Build from source |
| Linux | VST3, Standalone | Build from source |

All plugins in this suite are in beta. macOS and Linux release builds are not kept up to date yet, so the Windows x64 build is the current prebuilt download. Features and UI layouts can change between releases.

## Build from source

Requires CMake 3.22 or newer and a C++20 compiler. CMake fetches JUCE 8.0.9 and Catch2 v3.9.1 automatically via `FetchContent`.

```sh
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

To build and test only the `classic_vis_core` library without JUCE:

```sh
cmake -B build-core -DCMAKE_BUILD_TYPE=Release -DWCV_BUILD_PLUGIN=OFF
cmake --build build-core --parallel
ctest --test-dir build-core --output-on-failure
```

## License

Released under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. See [LICENSE](LICENSE) and [THIRD_PARTY.md](THIRD_PARTY.md).
