# Architecture

> **Languages:** English | [简体中文](Guide-03-Architecture-zh-CN)

## Class hierarchy

- **`FluWidget`** is the base class for most controls (eventually derives from `QWidget`).
- Chromeless window bases:
  - `FluFrameLessWidget` — frameless window (classic path)
  - `FluWindowKitWidget` — window-kit frameless path (from qwindowkit integration)
- Everything else derives from `QWidget`/`QPushButton`/`QProgressBar`/etc. and follows the W3C `Flu*` prefix.

## Theme system

- `FluThemeUtils` holds the current `FluTheme` (`Light`, `Dark`, `AtomOneDark`).
- `FluThemeUtils::setTheme()` emits the `themeChanged` signal; controls connect to it and re-apply styles.
- Controls load their per-theme QSS with `FluStyleSheetUtils::setQssByFileName("FluXxx.qss", widget, theme)`, which resolves the file from `stylesheet/<themeName>/FluXxx.qss` and schedules a batched stylesheet update (deduplicated).
- The runtime theme can also be set via `config/config.ini` (default `AtomOneDark`).

## Key patterns

```cpp
// 1. Per-theme styling on construction + on theme change
FluFoo::FluFoo(QWidget* parent) : FluWidget(parent) {
    onThemeChanged();
    connect(FluThemeUtils::getUtils(), &FluThemeUtils::themeChanged, this, [this](FluTheme) { onThemeChanged(); });
}

void FluFoo::onThemeChanged() {
    FluStyleSheetUtils::setQssByFileName("FluFoo.qss", this, FluThemeUtils::getUtils()->getTheme());
}
```

```cpp
// 2. QSS state switching via property selectors
// FluToggleButton uses:  FluToggleButton[toggled=true]  /  [toggled=false]
void FluToggleButton::setToggled(bool toggled) {
    if (m_isToggled == toggled) return;
    m_isToggled = toggled;
    setProperty("toggled", m_isToggled);
    style()->polish(this);   // force QSS property refresher
    update();
    emit toggledChanged(m_isToggled);
}
```

```cpp
// 3. Custom-painted animated controls
// Rewrite paintEvent() + drive repaints with QPropertyAnimation or QTimer
// e.g. FluProgressBar indeterminate: two staggered chunks, 2.0s loop, spline ease
//      FluProgressRing: 3ms QTimer rotating an arc
```

```cpp
// 4. Top-level floating pills (tooltip)
// Qt::ToolTip | FramelessWindowHint + WA_ShowWithoutActivating + WA_TranslucentBackground
// QTimer for hover delay + QPropertyAnimation (167ms) fade in/out — see FluToolTip
```

## Icons

- `FluAwesomeType` (in `FluDef.h`) enumerates the Segoe Fluent Icons glyphs (2300+).
- Rendered through the `Segoe_Fluent_Icons.ttf` font shipped in `res/`.
- Icon buttons/text button-glyph combos use it directly (e.g. `FluIconButton`, icon items of `FluCommandBar`, `FluMSNavigationItem`).

## Animation conventions

- Use `QPropertyAnimation` for tweened transitions (theme fades, value transitions).
- Use `QTimer` for repeated repaint loops; prefer ~16ms for 60fps.
- WinUI3-aligned controls should match the official durations (e.g. FluProgressBar value/fade = **167ms**; indeterminate loop = **2.0s**).

## Performance notes

- Controls with `QSS`-driven painting should call `setTextVisible(false)` etc. to avoid expensive text layout each paint.
- Batch theme changes (the themeChanged signal storms) are coalesced by `FluStyleSheetUtils` schedule/apply mechanism.