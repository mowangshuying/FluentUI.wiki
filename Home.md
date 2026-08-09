> **Languages:** English | [简体中文](Home.zh-CN)

Welcome to the **FluentUI** wiki!

FluentUI is a Qt 6 / C++17 Fluent Design component library that brings the Microsoft WinUI 3 (Fluent) look and feel to desktop applications. It ships with a ready-made **Gallery** demo application (59 control pages) and **76 single-control examples**.

## Features

- **187 Fluent Design controls** — buttons, inputs, navigation, flyouts, data grids, timeline, color pickers and more
- **Three built-in themes** — `light`, `dark`, `atomOneDark`, each with 195 per-control QSS stylesheets (585 total)
- **WinUI 3 alignment** — visual specs, animations and state transitions derived from the official `microsoft-ui-xaml` sources
- **Frameless / chromeless windows** — `FluFrameLessWidget` and `FluWindowKitWidget` base classes (framelesshelper & qwindowkit statically linked)
- **2300+ icons** — Segoe Fluent Icons font mapped through the `FluAwesomeType` enum
- **Internationalization** — `en-US` / `zh-CN` translation files for controls and gallery
- **Custom-painted animated controls** — e.g. `FluProgressBar` (WinUI3-style indeterminate dual-chunk animation), `FluProgressRing`, `FluToolTip` (top-level fade-in/out)
- **PySide6 bindings** — optional Python bindings (`FluWidget`, `FluPushButton`, `FluIconButton`)

## Documentation

- [ENG-01 Getting started](ENG-01-Getting-Started) — build & run
- [ENG-02 Project structure](ENG-02-Project-Structure)
- [ENG-03 Architecture & key patterns](ENG-03-Architecture)
- [ENG-04 Controls catalog](ENG-04-Controls)
- [ENG-05 Theming and QSS](ENG-05-Theming)
- [ENG-06 Python bindings](ENG-06-Python-Bindings)
- [ENG-07 Contributing](ENG-07-Contributing)

## Control deep-dives

Usage examples and API reference for the most frequently used controls (each page has a 简体中文 counterpart):

**Buttons**
- [FluPushButton](FluPushButton) — standard button
- [FluIconButton](FluIconButton) — icon button
- [FluToggleButton](FluToggleButton) — toggle/checked button
- [FluDropDownButton](FluDropDownButton) — button with a drop-down menu
- [FluSplitButton](FluSplitButton) — split button
- [FluRepeatButton](FluRepeatButton) — repeat/counter button

**Input**
- [FluLineEdit](FluLineEdit) — single-line text input
- [FluPasswordBox](FluPasswordBox) — password input with reveal
- [FluAutoSuggestBox](FluAutoSuggestBox) — text input with suggestions
- [FluSlider](FluSlider) — WinUI3-style slider
- [FluRatingControl](FluRatingControl) — star rating

**Selection**
- [FluCheckBox](FluCheckBox) — check box
- [FluRadioButton](FluRadioButton) — radio button
- [FluToggleSwitch](FluToggleSwitch) — on/off switch
- [FluComboBoxEx](FluComboBoxEx) — drop-down list

**Data**
- [FluListView](FluListView) — list view
- [FluTableView](FluTableView) — table view
- [FluTreeView](FluTreeView) — tree view
- [FluPagination](FluPagination) — pagination control

**Navigation**
- [FluHNavigationView](FluHNavigationView) — top navigation bar
- [FluVNavigationView](FluVNavigationView) — side navigation panel

**Overlay & feedback**
- [FluToolTip](FluToolTip) — hover tooltip with 8 placements
- [FluProgressBar](FluProgressBar) — WinUI3 progress bar
- [FluProgressRing](FluProgressRing) — circular progress
- [FluInfoBadge](FluInfoBadge) — numeric badge

---
[简体中文](Home.zh-CN)