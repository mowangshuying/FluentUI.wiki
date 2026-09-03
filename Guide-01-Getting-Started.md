# Getting started

> **Languages:** English | [简体中文](Guide-01-Getting-Started-zh-CN)

## Requirements

- Qt **6.9.0** (MSVC 2022 64-bit) installed at `C:/Qt` (older versions 5.15.2 / 6.5.1 / 6.8.1 also present locally)
- CMake **>= 3.20**
- C++17
- Visual Studio 17 2022 (or Ninja via CMake presets)
- Qt modules: `Core`, `Widgets`, `Svg`, `Charts`, `Core5Compat`

## Build

```bash
# Configure with the Visual Studio 17 2022 generator
mkdir build && cd build
cmake -DCMAKE_PREFIX_PATH=C:/Qt/6.9.0/msvc2022_64 -G"Visual Studio 17 2022" -A x64 ..

# Compile (Debug configuration by default)
cmake --build . --config Debug
```

> Build output goes to `build/debug/bin/` (`Gallery.exe`, `Examples.exe`, ...).

## Run the Gallery

```powershell
# Qt runtime DLLs must be on PATH first
$env:PATH = "C:\Qt\6.9.0\msvc2022_64\bin;" + $env:PATH
& "build\debug\bin\Gallery.exe"
```

The Gallery lists all 59 control pages with live demos and code examples.

## CMake presets

`CMakeUserPresets.json` includes a `6.8.1_msvc2022_64` preset (Ninja x64, `QTDIR=C:/Qt/6.8.1/msvc2022_64`), useful for editing without reconfiguring the VS generator.

### CMake options

| Option | Default | Description |
|--------|---------|-------------|
| `USE_QRC` | `TRUE` | Use Qt resource files (`.qrc`) |
| `BUILD_GALLERY` | `TRUE` | Build the Gallery demo app |
| `BUILD_ICONTOOL` | `FALSE` | Build the icon tool |
| `BUILD_PYTHON_BINDINGS` | `FALSE` | Build PySide6 Python bindings |

## Helper scripts

The `scripts/` folder contains batch/powershell helpers:

- `build&pack.bat` — vcvarsall + Ninja + Qt 6.9.0 Release, builds everything & packages
- `package.bat` — assembles a distributable folder (runtime res, QSS, code samples, i18n, windeployqt)
- `clean.bat` — removes the `build/` directory
- `format.bat` / `format.sh` — clang-format the whole tree
- `lupdate.bat` / `lrelease.bat` — refresh / release translation files
- `pushTag.bat` — push git tags to origin
- `dellogs.bat` — clean log files

## Python bindings (optional)

```bash
cmake -DBUILD_PYTHON_BINDINGS=ON -DCMAKE_PREFIX_PATH=C:/Qt/6.8.1/msvc2022_64 -G"Visual Studio 17 2022" -A x64 ..
cmake --build . --config Release --target FluentUI
```

The module is produced at `build/bindings/PySide6/Release/FluentUI.pyd`; tested with `python bindings/PySide6/test_bindings.py`. See [ENG-06 Python bindings](Guide-06-Python-Bindings).