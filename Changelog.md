# Changelog

> **Languages:** English | [简体中文](Changelog-zh-CN)

Release notes are maintained in the main repository under [`docs/`](https://github.com/mowangshuying/FluentUI/tree/master/docs).

## v1.0.8 (2026-08-02)

Highlights (full notes: [`docs/release-notes-1.0.8.md`](https://github.com/mowangshuying/FluentUI/blob/master/docs/release-notes-1.0.8.md), 289 commits since 2025-10):

- **PySide6 Python bindings (new)** — Shiboken6-based bindings, wheel packaging (`PySide6FluentUI`), covering buttons, inputs, navigation, containers, dialogs, window controls and utils; `FluStackedLayoutWrap` added to bypass Shiboken's QLayout limitation.
- **FluHNavigation refactor** — Gallery horizontal navigation with switching animation, flyout sub-items, custom-painted `FluHNavigationIndicator`, cross-session state persistence and 10+ fixes.
- **WinUI3-style vertical navigation** — item layout, icon rendering, indicator height animation and corner radius refinements.
- **Theme switching performance** — `themeChanged` deferred via `QTimer::singleShot`, batched QSS updates with caching; click response reduced from ~13 s to <1 ms.
- **Engineering restructure** — lowercase top-level directories, scripts centralized in `scripts/`, all 3rdparty libraries statically linked, IconTool removed.
