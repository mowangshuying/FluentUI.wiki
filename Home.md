# FluentUI Wiki

> **Languages:** English | [简体中文](Home-zh-CN)

Welcome to the **FluentUI** wiki — the documentation hub for a Qt 6 / C++17 Fluent Design component library that brings the Microsoft WinUI 3 look and feel to desktop applications. It ships with a **Gallery** demo (59 control pages) and **76 single-control examples**.

## Features

- **187 Fluent Design controls** — buttons, inputs, navigation, flyouts, data grids, timeline, color pickers and more
- **Three built-in themes** — `light`, `dark`, `atomOneDark`, each with per-control QSS stylesheets (585 total)
- **WinUI 3 alignment** — visual specs, animations and state transitions derived from the official `microsoft-ui-xaml` sources
- **Frameless / chromeless windows** — `FluFrameLessWidget` and `FluWindowKitWidget` base classes (framelesshelper & qwindowkit statically linked)
- **2300+ icons** — Segoe Fluent Icons font mapped through the `FluAwesomeType` enum
- **Internationalization** — `en-US` / `zh-CN` translation files for controls and gallery
- **Custom-painted animated controls** — e.g. `FluProgressBar` (WinUI3-style indeterminate animation), `FluProgressRing`, `FluToolTip` (top-level fade-in/out)
- **PySide6 bindings** — optional Python bindings (`FluWidget`, `FluPushButton`, `FluIconButton`)

## Start here

| Section | What you get |
|---|---|
| [Getting Started](Guide-01-Getting-Started) | Build & run the library, Gallery and examples |
| [Project Structure](Guide-02-Project-Structure) | Repository layout and module map |
| [Architecture](Guide-03-Architecture) | Base classes, key patterns and design decisions |
| [Controls Catalog](Guide-04-Controls) | All 187 controls grouped by function — every one links to a dedicated page |
| [Theming & QSS](Guide-05-Theming) | Theme system, QSS conventions and state selectors |
| [Python Bindings](Guide-06-Python-Bindings) | PySide6 bindings build & usage |
| [Contributing](Guide-07-Contributing) | How to add/fix controls |

## Topics

- [Icons — using the Segoe Fluent Icons font](Topic-Icons)
- [Frameless windows — framelesshelper & qwindowkit](Topic-Frameless-Windows)
- [Examples index — all 76 runnable demos](Examples-Index)
- [FAQ](FAQ) · [Changelog](Changelog)

## Control documentation

Every control has a dedicated page with overview, usage, full API tables, styling notes and related controls. Browse them via the **sidebar** on the right, or start from the [Controls Catalog](Guide-04-Controls).

Highlighted controls: [FluPushButton](FluPushButton) · [FluIconButton](FluIconButton) · [FluLineEdit](FluLineEdit) · [FluComboBox](FluComboBox) · [FluListView](FluListView) · [FluToolTip](FluToolTip) · [FluProgressBar](FluProgressBar) · [FluHNavigationView](FluHNavigationView) · [FluVNavigationView](FluVNavigationView) · [FluFrameLessWidget](FluFrameLessWidget)
