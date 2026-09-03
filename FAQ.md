# FAQ

> **Languages:** English | [简体中文](FAQ-zh-CN)

## Which Qt version do I need?

Qt **6.9.0** (MSVC 2022 64-bit) is the primary supported version; the library requires C++17, CMake >= 3.20 and the Qt modules `Core`, `Widgets`, `Svg`, `Charts`, `Core5Compat`. See [Getting Started](Guide-01-Getting-Started).

## How do I switch themes at runtime?

Call `FluThemeUtils::getUtils()->setTheme(FluTheme::Dark)` (or `Light` / `AtomOneDark`). It emits `themeChanged`, and every control reloads its own QSS automatically. See [Theming & QSS](Guide-05-Theming).

## Why does changing a property not update the appearance?

Fluent controls use QSS *property selectors* (e.g. `[toggled=true]`). After `setProperty(...)` you must call `style()->polish()` (or trigger it via the control's setter) so Qt re-evaluates the selector. Control setters provided by the library already do this.

## How do I use icons?

Icons come from the **Segoe Fluent Icons** font mapped by the `FluAwesomeType` enum (2300+ glyphs). Use `FluIconButton(FluAwesomeType::Add, this)` or any control accepting `FluAwesomeType`. See [Icons](Topic-Icons).

## Can I use FluentUI from Python?

Yes — experimental PySide6 bindings are available (built with Shiboken6). Currently exported controls are limited (`FluWidget`, `FluPushButton`, `FluIconButton` in the base build). See [Python Bindings](Guide-06-Python-Bindings).

## How do I create a frameless window with a custom title bar?

Inherit `FluFrameLessWidget` (framelesshelper based) or `FluWindowKitWidget` (qwindowkit based), or use the ready-made `FluMSWindow` shell. See [Frameless Windows](Topic-Frameless-Windows).

## Where are the runnable examples?

`examples/` contains 76 single-control demos built as `Examples.exe`; the full showcase is `Gallery.exe` (59 control pages). See the [Examples Index](Examples-Index).

## How do I customize the styling of a control?

Each control loads `stylesheet/{theme}/<ControlName>.qss`. You can (a) edit the shipped QSS, (b) call `setStyleSheet` after construction for per-instance overrides, or (c) use property-paintable controls such as `FluPPushButton` / `FluPMenu` which expose colors as Q_PROPERTYs.

## Does FluentUI work on Qt 5?

No. The library targets Qt 6 only (C++17, Qt 6 APIs such as `QStringView`/newer signal overloads are used).
