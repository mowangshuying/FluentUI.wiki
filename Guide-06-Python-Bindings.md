# Python bindings

> **Languages:** English | [简体中文](Guide-06-Python-Bindings-zh-CN)

FluentUI can be built as a **PySide6** module (via Shiboken6), letting you use the controls from Python.

## Requirements

- PySide6 **6.8.3** and Shiboken6 (Pip-installable)
- Qt **6.8.1** MSVC 2022 (bindings are built against this Qt version)

## Build

```bash
cmake -DBUILD_PYTHON_BINDINGS=ON -DCMAKE_PREFIX_PATH=C:/Qt/6.8.1/msvc2022_64 -G"Visual Studio 17 2022" -A x64 ..
cmake --build . --config Release --target FluentUI
```

The module is produced at:

```
build/bindings/PySide6/Release/FluentUI.pyd
```

## Exported types

Currently exported:

- `FluWidget`
- `FluPushButton`
- `FluIconButton`

## Test

```bash
python bindings/PySide6/test_bindings.py
```

> **Note:** when a control's API changes (e.g. adding a signal like `FluToggleButton::toggledChanged`), the Shiboken type system must be regenerated for the new API to appear in the Python module. This is a manual regeneration step, not performed automatically by the build.