# Controls catalog

> **Languages:** English | [简体中文](CHN-04-控件清单)

FluentUI ships **187 controls** in `controls/` (static library `FluentUI::Controls`). All are named with the `Flu` prefix and mostly pair a `.h`/`.cpp`. Below they are grouped by function.

## Basic / Buttons (16)

`FluPushButton`, `FluIconButton`, `FluToggleButton`, `FluHyperLinkButton`, `FluRepeatButton`, `FluDropDownButton`, `FluSplitButton`, `FluGraphicalButton`, `FluRotationButton`, `FluScaleButton`, `FluStyleButton`, `FluThemeButton`, `FluAppBarButton`, `FluAppBarToggleButton`, `FluPPushButton`, `FluWindowkitButton`

A Fluent-style primary/subtle button set supporting normal/hover/pressed states and per-theme QSS. `FluToggleButton` is a switchable button using the `[toggled=true]` property selector + `style()->polish()`.

**Deep dives:**
- [FluPushButton](FluPushButton)
- [FluIconButton](FluIconButton)
- [FluToggleButton](FluToggleButton)
- [FluDropDownButton](FluDropDownButton)
- [FluSplitButton](FluSplitButton)
- [FluRepeatButton](FluRepeatButton)

## Toggles & Selection (9)

`FluCheckBox`, `FluRadioButton`, `FluToggleSwitch`, `FluSegmented`, `FluSegmentedItem`, `FluComboBoxEx`, `FluHRadioGroupBox`, `FluVRadioGroupBox`, `FluRatingControl`

Selection controls with rounded Fluent styling; `FluComboBoxEx` adds an expand animation and icon items.

**Deep dives:**
- [FluCheckBox](FluCheckBox)
- [FluRadioButton](FluRadioButton)
- [FluToggleSwitch](FluToggleSwitch)
- [FluComboBoxEx](FluComboBoxEx)
- [FluRatingControl](FluRatingControl)

## Input (28)

`FluLineEdit`, `FluSearchLineEdit`, `FluPasswordBox`, `FluTextEdit`, `FluTextEditWrap`, `FluAutoSuggestBox`, `FluSpinBox`, `FluDoubleSpinBox`, `FluSlider`, `FluShortcutPicker`, `FluShortcutPickerDlg`, `FluIntValidator`, `FluDatePicker`, `FluDatePickerView`, `FluDatePickerViewMask`, `FluTimePicker24H`, `FluTimePicker24HView`, `FluTimePickerAP`, `FluTimePickerAPView`, `FluTimePickerViewMask`, `FluAmPmView`, `FluCalendarDatePicker`, `FluCalendarView`, `FluCalendarViewTitle`, `FluCalendarItem`, `FluCalendarSelectDayView`, `FluCalendarSelectMonthView`, `FluCalendarSelectYearView`

Text fields, numeric pickers, and the calendar/date/time picker family with day/month/year and 24H/AM-PM view switching.

**Deep dives:**
- [FluLineEdit](FluLineEdit)
- [FluPasswordBox](FluPasswordBox)
- [FluAutoSuggestBox](FluAutoSuggestBox)
- [FluSlider](FluSlider)

## Data & Collection (29)

`FluListView`, `FluListViewItem`, `FluListViewItemDelegate`, `FluTableView`, `FluTableItemDelegate`, `FluTreeView`, `FluTreeViewItemDelegate`, `FluTabView`, `FluTabWidget`, `FluTabBar`, `FluTabBarItem`, `FluTabBarContent`, `FluPivot`, `FluPivotTitleBar`, `FluPivotTitleBarItem`, `FluPagination`, `FluPaginationItem`, `FluHFlipView`, `FluVFlipView`, `FluLoopView`, `FluTimeLine`, `FluTimeLineItem`, `FluTimeLineIcon`, `FluCommandBar`, `FluCommandBarItem`, `FluCommandBarIconItem`, `FluCommandBarIconTextItem`, `FluCommandBarSplitItem`, `FluCommandBarItemType`

Views, tab/pivot containers, pagination, flip/loop carousels, timelines, and command bars.

**Deep dives:**
- [FluListView](FluListView)
- [FluTableView](FluTableView)
- [FluTreeView](FluTreeView)
- [FluPagination](FluPagination)

## Navigation (22)

`FluHNavigationView`, `FluVNavigationView`, `FluMSNavigationView`, `FluMenuBar`, `FluPMenuBar`, plus their item/widget types:
`FluHNavigationItem`, `FluHNavigationIconTextItem`, `FluHNavigationFlyIconTextItem`, `FluHNavigationSearchItem`, `FluHNavigationSettingsItem`, `FluHNavigationMoreItem`, `FluHNavigationIndicator`, `FluVNavigationItem`, `FluVNavigationIconTextItem`, `FluVNavigationFlyIconTextItem`, `FluVNavigationSearchItem`, `FluVNavigationSettingsItem`, `FluVNavigationMenuItem`, `FluVNavigationIndicator`, `FluMSNavigationItem`, `FluStackedLayout`, `FluStackedLayoutWrap`

Horizontal / vertical / Microsoft-Style navigation bars with adaptive collapsing, search, "more" and settings items.

**Deep dives:**
- [FluHNavigationView](FluHNavigationView)
- [FluVNavigationView](FluVNavigationView)

## Flyout & Popup (20)

`FluVFlyout`, `FluMenu`, `FluRoundMenu`, `FluPMenu`, `FluRoundMenuView`, `FluToolTip`, `FluConfirmFlyout`, `FluColorFlyout`, `FluCompleterMenu`, `FluSystemTrayMenu`, `FluSystemTrayIcon`, `FluAction`, `FluMenuItemDelegate`, `FluShortcutMenuItemDelegate`, `FluIndicatorMenuItemDeleage`, `FluIndicatorRoundMenu`, `FluSubMenuItemWidget`, `FluMenuAniMgr`, `FluPMenuStyle`, `FluPMenuBarStyle`

Popups, menus and the top-level fading `FluToolTip` (hover delay + 167ms fade).

**Deep dives:**
- [FluToolTip](FluToolTip)

## Overlay & Feedback (7)

`FluDialog`, `FluMessageBox`, `FluInfoBar`, `FluInfoBarMgr`, `FluTeachingTip`, `FluTeachingTipContent`, `FluBusyProgressRing`

Dialogs, message boxes, info bars, teaching tips and busy indicators.

**Deep dives:**
- [FluInfoBar](FluInfoBar)

## Media & Graphics (16)

`FluImageBox`, `FluGifBox`, `FluScintilla`, `FluTerminalWidget`, `FluStar`, `FluTriangle`, `FluColorView`, `FluColorViewGradient`, `FluColorViewHHandle`, `FluColorViewVHandle`, `FluColorButton`, `FluColorPickerButton`, `FluColorLabel`, `FluCodeBox`, `FluCodeExpander`, `FluCodeSyntaxHighlighter`

Image/gif display, code/terminal editing, color pickers and the code sample expander used by the Gallery.

## Indicators & Info (5)

`FluDotInfoBadge`, `FluInfoBadge`, `FluProgressBar`, `FluProgressRing`, `FluRatingControl`

`FluProgressBar` is custom-painted accumulator with WinUI3-aligned indeterminate animation.

**Deep dives:**
- [FluProgressBar](FluProgressBar)
- [FluProgressRing](FluProgressRing)
- [FluInfoBadge](FluInfoBadge)

## Layout & Container (28)

`FluFlowLayout`, `FluDockManager`, `FluHScrollView`, `FluVScrollView`, `FluFWScrollView`, `FluScrollArea`, `FluScrollBar` (+ `FluScrollBarTrunk`/`FluScrollBarHandle`/`FluScrollBarArrowButton`), `FluScrollDelegate`, `FluHSplitLine`, `FluVSplitLine`, `FluBorder`, `FluLabel`, `FluExpander`, `FluHCard`, `FluVCard`, `FluDisplayBox`, `FluDisplayBoxEx`, `FluDisplayIconBox`, `FluInstructions`, `FluSettingsLabelBox`, `FluSettingsSelectBox`, `FluSettingsVersionBox`, `FluThread`, `FluValueObject`, `FluWidget`

Layouts, scroll containers, splitters, cards, display boxes and helper/container widgets.

## Chromeless Window (7)

`FluFrameLessWidget`, `FluFrameLessWidgetEx`, `FluMSWindow`, `FluWindowKitWidget`, `FluWindowKitWindow`, `FluWindowKitTitleBar`, `FluFrameLessTitleBar`

Frameless draggable/sizable windows (framelesshelper & qwindowkit), with optional title bars.

## Highlighted controls

| Control | What it does |
|---------|--------------|
| `FluPushButton` | Basic Fluent primary button |
| `FluIconButton` | Icon button using Segoe Fluent Icons font |
| `FluToggleButton` | Switchable button via property-selector QSS |
| `FluLineEdit` | Text input with focus highlight |
| `FluComboBoxEx` | Dropdown with expand animation + icon items |
| `FluListView` | List view with custom delegate + styled scrollbar |
| `FluToolTip` | Top-level fading tooltip (hover delay + 167ms fade) |
| `FluProgressBar` | Custom-painted progress, determinate + indeterminate |
| `FluHNavigationView` / `FluVNavigationView` | Adaptive navigation bars |
| `FluFrameLessWidget` | Frameless window base (drag/resize/shadow) |
| `FluRoundMenu` | Rounded popup menu with submenu animation |
| `FluScintilla` / `FluCodeBox` / `FluTerminalWidget` | Code / terminal controls with syntax highlighting |