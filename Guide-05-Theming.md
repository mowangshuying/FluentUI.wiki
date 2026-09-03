# Theming and QSS

> **Languages:** English | [简体中文](Guide-05-Theming-zh-CN)

FluentUI ships **three themes**: `light`, `dark`, and `atomOneDark`. Every control has its own QSS file in `stylesheet/<theme>/FluXxx.qss`, plus page-level QSS for the Gallery (`FluXxxPage.qss`). 195 files per theme → 585 total.

## How themes are applied

1. `FluThemeUtils::setTheme(FluTheme)` — switch global theme, emits `themeChanged`.
2. Each control's `onThemeChanged()` slot calls `FluStyleSheetUtils::setQssByFileName("FluXxx.qss", this, theme)`.
3. The style sheet is applied with property refresh (`style()->polish`) so selector changes take effect immediately.

## QSS conventions

- Controls style themselves with their class name: `FluPushButton { ... }`, `FluToggleButton { ... }`.
- **State selectors** use custom Qt properties, e.g.:

```css
/* FluToggleButton */
FluToggleButton[toggled=false] { background-color: rgb(251, 251, 251); color: rgb(26, 26, 26); }
FluToggleButton[toggled=true]  { background-color: rgb(0, 90, 158);   color: white; }
```

- `:hover`, `:pressed`, `:disabled` pseudo-states are used where a control needs interaction feedback.
- Sub-controls appear where Qt styling supports them (`QProgressBar::chunk` is not used anymore — `FluProgressBar` moved to custom painting in `paintEvent`).

## WinUI3 alignment

Several controls were aligned against the official `microsoft-ui-xaml` source:

| Control | Aligned spec |
|---------|--------------|
| `FluProgressBar` | 3px height, 1px centered track, 1.5px bar / 0.5px track corner radius, dual-chunk indeterminate (2.0s, spline), Error/Paused states (167ms fade) |
| `FluToggleButton` | checked = accent fill; text `#FFFFFF` on light, `#000000` on dark |
| `FluToolTip` | 9px max width 320, 1px border, 4px radius, 167ms fade |

Default theme resource values (WinUI3):

| State | Light | Dark |
|-------|-------|------|
| Track | `#72000000` | `#8BFFFFFF` |
| Accent fill | system accent (Light → Dark1) | system accent (Dark → Light2) |
| Checked text | `#FFFFFF` | `#000000` |
| Error fill | `#792327` | `#FF99A4` |
| Paused fill | `#FCE100` | `#FCE100` |

## Modifying a theme

1. Find `stylesheet/<theme>/FluXxx.qss`.
2. Edit colors/layout for that theme.
3. Keep the three themes consistent (same structure, palette differing).
4. Register new/changed file in `controls/CMakeLists.txt` & `controls/ControlsQss.qrc` (if adding a new QSS) or an existing `FluXxxPage.qss` in `gallery/`.

## Gallery code samples

The Gallery code expander ("View code") loads `code/FluXxxPageCodeN.md` registered in `gallery/GalleryCode.qrc` and `gallery/CMakeLists.txt`.