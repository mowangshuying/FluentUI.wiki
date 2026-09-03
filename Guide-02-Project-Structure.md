# Project structure

> **Languages:** English | [简体中文](Guide-02-Project-Structure-zh-CN)

```
FluentUI/
├── controls/      # 187 Fluent controls — static library `FluentUI::Controls`
├── utils/         # theme / icon / config utilities — static library `FluentUI::Utils`
├── gallery/       # Gallery demo app — executable, 59 control pages
├── examples/      # single-control demos — executable, 76 demos
├── bindings/      # PySide6 bindings (Shiboken6 generated)
├── 3rdparty/      # third-party libs integrated from source (framelesshelper, qwindowkit — statically linked, no separate DLLs)
├── stylesheet/    # QSS files: light / dark / atomOneDark — 195 per theme (585 total)
├── code/          # Markdown code samples shown by the Gallery code expander (61 files)
├── i18n/          # Translations — Controls & Gallery .ts/.qm for en-US / zh-CN
├── scripts/       # build / package / clean / format / lupdate / lrelease / pushTag / dellogs
├── res/           # resources & images (ControlImages, Segoe_Fluent_Icons.ttf, ...)
├── config/        # runtime configuration (config.ini)
├── docs/          # project documents & screenshots
└── build/         # CMake build tree (gitignored)
```

## Library targets

- `FluentUI::Controls` — all 187 `Flu*` controls
- `FluentUI::Utils` — `FluThemeUtils`, `FluStyleSheetUtils`, icon/config helpers

## Examples layout

Each `examples/FluXxxDemo` pairs a `.h`/`.cpp` with a page in the Gallery; `examples/main.cpp` currently instantiates a single demo (e.g. `FluProgressBarDemo`).