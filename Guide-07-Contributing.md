# Contributing

> **Languages:** English | [简体中文](Guide-07-Contributing-zh-CN)

## Code style

- `.clang-format` is based on the Google style.
- Indentation: **4 spaces**; column limit: **249**.
- All controls are named with the `Flu` prefix (`FluPushButton`).
- Header/source pairs: `FluXxx.h` / `FluXxx.cpp`.
- Enable code formatting via `scripts/format.bat` (or `format.sh`).

## Commit convention

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>
```

- `type` must be one of: `feat`, `docs`, `fix`, `refactor`, `chore`, `perf`, `style`, `test`.
- `scope`, `subject` and the commit body are written in **English** (no Chinese in commit messages).
- One commit does one thing — do not mix unrelated changes.

Examples:

```
feat(FluToolTip): add ToolTip control with 8 placements and gallery page
fix(FluProgressBar): align with the WinUI3 spec and fix state fade transitions
docs(gallery): add code samples for the ProgressBar and InfoBadge example boxes
```

## Adding a new control

1. Create `FluXxx.h` / `FluXxx.cpp` in `controls/`, deriving from the appropriate Qt/Fluent base.
2. Add a per-theme QSS `stylesheet/<theme>/FluXxx.qss` (three themes) and register it in `controls/CMakeLists.txt` and `controls/ControlsQss.qrc`.
3. Follow the theme pattern: constructor calls `onThemeChanged()` and connects to `FluThemeUtils::themeChanged`.
4. Add a Gallery page `FluXxxPage` (in `gallery/`) with a DisplayBox demo and a `code/FluXxxPageCode1.md` sample; register the page in `gallery/FluGalleryWindow.cpp`, `gallery/CMakeLists.txt` and the Gallery `.qrc` files.
5. Optionally add a single-control `examples/FluXxxDemo`.

## WinUI3 alignment

When (re)implementing a control, prefer matching the official `microsoft-ui-xaml` spec (dimensions, corner radius, theme colors, animation durations). See [ENG-05 Theming](Guide-05-Theming) for the reference values.

## Testing

- The Gallery and the `examples/` demos are the primary manual verification surface.
- Controls are built into the `FluentUI::Controls` static library; run `cmake --build` to verify compilation.
- Python binding changes additionally require regenerating Shiboken types and running `bindings/PySide6/test_bindings.py`.