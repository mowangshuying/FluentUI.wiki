# 控件清单

> **语言：** [English](ENG-04-Controls) | 简体中文

FluentUI 提供 **187 个控件**（静态库 `FluentUI::Controls`），全部以 `Flu` 前缀命名，通常成对呈现 `.h`/`.cpp`。以下按功能分组。

## 基础 / 按钮（16）

`FluPushButton`、`FluIconButton`、`FluToggleButton`、`FluHyperLinkButton`、`FluRepeatButton`、`FluDropDownButton`、`FluSplitButton`、`FluGraphicalButton`、`FluRotationButton`、`FluScaleButton`、`FluStyleButton`、`FluThemeButton`、`FluAppBarButton`、`FluAppBarToggleButton`、`FluPPushButton`、`FluWindowkitButton`

Fluent 风格的主/次按钮集合，支持 normal/hover/pressed 状态与主题 QSS 切换。`FluToggleButton` 是可切换状态的按钮，通过 `[toggled=true]` 属性选择器 + `style()->polish()` 实现。

**详解：**
- [FluPushButton](FluPushButton-zh-CN)
- [FluIconButton](FluIconButton-zh-CN)
- [FluToggleButton](FluToggleButton-zh-CN)
- [FluDropDownButton](FluDropDownButton-zh-CN)
- [FluSplitButton](FluSplitButton-zh-CN)
- [FluRepeatButton](FluRepeatButton-zh-CN)

## 开关与选择（9）

`FluCheckBox`、`FluRadioButton`、`FluToggleSwitch`、`FluSegmented`、`FluSegmentedItem`、`FluComboBoxEx`、`FluHRadioGroupBox`、`FluVRadioGroupBox`、`FluRatingControl`

带圆角 Fluent 风格的选择控件；`FluComboBoxEx` 增加展开动画与图标项。

**详解：**
- [FluCheckBox](FluCheckBox-zh-CN)
- [FluRadioButton](FluRadioButton-zh-CN)
- [FluToggleSwitch](FluToggleSwitch-zh-CN)
- [FluComboBoxEx](FluComboBoxEx-zh-CN)
- [FluRatingControl](FluRatingControl-zh-CN)

## 输入（28）

`FluLineEdit`、`FluSearchLineEdit`、`FluPasswordBox`、`FluTextEdit`、`FluTextEditWrap`、`FluAutoSuggestBox`、`FluSpinBox`、`FluDoubleSpinBox`、`FluSlider`、`FluShortcutPicker`、`FluShortcutPickerDlg`、`FluIntValidator`、`FluDatePicker`、`FluDatePickerView`、`FluDatePickerViewMask`、`FluTimePicker24H`、`FluTimePicker24HView`、`FluTimePickerAP`、`FluTimePickerAPView`、`FluTimePickerViewMask`、`FluAmPmView`、`FluCalendarDatePicker`、`FluCalendarView`、`FluCalendarViewTitle`、`FluCalendarItem`、`FluCalendarSelectDayView`、`FluCalendarSelectMonthView`、`FluCalendarSelectYearView`

文本输入框、数值选择器，以及具备日/月/年、24H/AM-PM 视图切换的日历/日期/时间选择器家族。

**详解：**
- [FluLineEdit](FluLineEdit-zh-CN)
- [FluPasswordBox](FluPasswordBox-zh-CN)
- [FluAutoSuggestBox](FluAutoSuggestBox-zh-CN)
- [FluSlider](FluSlider-zh-CN)

## 数据与集合（29）

`FluListView`、`FluListViewItem`、`FluListViewItemDelegate`、`FluTableView`、`FluTableItemDelegate`、`FluTreeView`、`FluTreeViewItemDelegate`、`FluTabView`、`FluTabWidget`、`FluTabBar`、`FluTabBarItem`、`FluTabBarContent`、`FluPivot`、`FluPivotTitleBar`、`FluPivotTitleBarItem`、`FluPagination`、`FluPaginationItem`、`FluHFlipView`、`FluVFlipView`、`FluLoopView`、`FluTimeLine`、`FluTimeLineItem`、`FluTimeLineIcon`、`FluCommandBar`、`FluCommandBarItem`、`FluCommandBarIconItem`、`FluCommandBarIconTextItem`、`FluCommandBarSplitItem`、`FluCommandBarItemType`

视图、标签页/枢轴容器、分页、翻转/轮播、时间线以及命令栏。

**详解：**
- [FluListView](FluListView-zh-CN)
- [FluTableView](FluTableView-zh-CN)
- [FluTreeView](FluTreeView-zh-CN)
- [FluPagination](FluPagination-zh-CN)

## 导航（22）

`FluHNavigationView`、`FluVNavigationView`、`FluMSNavigationView`、`FluMenuBar`、`FluPMenuBar`，以及各自的条目/部件类型：
`FluHNavigationItem`、`FluHNavigationIconTextItem`、`FluHNavigationFlyIconTextItem`、`FluHNavigationSearchItem`、`FluHNavigationSettingsItem`、`FluHNavigationMoreItem`、`FluHNavigationIndicator`、`FluVNavigationItem`、`FluVNavigationIconTextItem`、`FluVNavigationFlyIconTextItem`、`FluVNavigationSearchItem`、`FluVNavigationSettingsItem`、`FluVNavigationMenuItem`、`FluVNavigationIndicator`、`FluMSNavigationItem`、`FluStackedLayout`、`FluStackedLayoutWrap`

横向 / 纵向 / Microsoft 风格导航栏，支持自适应折叠、搜索、"更多"与设置项。

**详解：**
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)

## 浮出与弹出（20）

`FluVFlyout`、`FluMenu`、`FluRoundMenu`、`FluPMenu`、`FluRoundMenuView`、`FluToolTip`、`FluConfirmFlyout`、`FluColorFlyout`、`FluCompleterMenu`、`FluSystemTrayMenu`、`FluSystemTrayIcon`、`FluAction`、`FluMenuItemDelegate`、`FluShortcutMenuItemDelegate`、`FluIndicatorMenuItemDeleage`、`FluIndicatorRoundMenu`、`FluSubMenuItemWidget`、`FluMenuAniMgr`、`FluPMenuStyle`、`FluPMenuBarStyle`

弹出、菜单与顶层淡入淡出的 `FluToolTip`（悬停延迟 + 167ms 淡入淡出）。

**详解：**
- [FluToolTip](FluToolTip-zh-CN)

## 覆盖与反馈（7）

`FluDialog`、`FluMessageBox`、`FluInfoBar`、`FluInfoBarMgr`、`FluTeachingTip`、`FluTeachingTipContent`、`FluBusyProgressRing`

对话框、消息框、信息栏、教学提示与忙碌指示器。

**详解：**
- [FluInfoBar](FluInfoBar-zh-CN)

## 媒体与图形（16）

`FluImageBox`、`FluGifBox`、`FluScintilla`、`FluTerminalWidget`、`FluStar`、`FluTriangle`、`FluColorView`、`FluColorViewGradient`、`FluColorViewHHandle`、`FluColorViewVHandle`、`FluColorButton`、`FluColorPickerButton`、`FluColorLabel`、`FluCodeBox`、`FluCodeExpander`、`FluCodeSyntaxHighlighter`

图片/GIF 显示、代码/终端编辑、取色器，以及 Gallery 使用的代码示例折叠面板。

## 指示与信息（5）

`FluDotInfoBadge`、`FluInfoBadge`、`FluProgressBar`、`FluProgressRing`、`FluRatingControl`

`FluProgressBar` 是自定义绘制、附带 WinUI3 对齐不确定模式动画的进度累进条。

**详解：**
- [FluProgressBar](FluProgressBar-zh-CN)
- [FluProgressRing](FluProgressRing-zh-CN)
- [FluInfoBadge](FluInfoBadge-zh-CN)

## 布局与容器（28）

`FluFlowLayout`、`FluDockManager`、`FluHScrollView`、`FluVScrollView`、`FluFWScrollView`、`FluScrollArea`、`FluScrollBar`（+ `FluScrollBarTrunk`/`FluScrollBarHandle`/`FluScrollBarArrowButton`）、`FluScrollDelegate`、`FluHSplitLine`、`FluVSplitLine`、`FluBorder`、`FluLabel`、`FluExpander`、`FluHCard`、`FluVCard`、`FluDisplayBox`、`FluDisplayBoxEx`、`FluDisplayIconBox`、`FluInstructions`、`FluSettingsLabelBox`、`FluSettingsSelectBox`、`FluSettingsVersionBox`、`FluThread`、`FluValueObject`、`FluWidget`

布局、滚动容器、分割线、卡片、展示框与辅助/容器控件。

## 无边框窗口（7）

`FluFrameLessWidget`、`FluFrameLessWidgetEx`、`FluMSWindow`、`FluWindowKitWidget`、`FluWindowKitWindow`、`FluWindowKitTitleBar`、`FluFrameLessTitleBar`

可拖拽、可缩放的无边框窗口（framelesshelper 与 qwindowkit），可选标题栏。

## 重点控件

| 控件 | 功能 |
|------|------|
| `FluPushButton` | 基础 Fluent 主按钮 |
| `FluIconButton` | 使用 Segoe Fluent Icons 字体的图标按钮 |
| `FluToggleButton` | 通过属性选择器 QSS 切换状态的按钮 |
| `FluLineEdit` | 带焦点高亮的文本输入框 |
| `FluComboBoxEx` | 带展开动画与图标项的下拉框 |
| `FluListView` | 自定义 delegate + 美化滚动条的列表视图 |
| `FluToolTip` | 顶层淡入淡出气泡提示（悬停延迟 + 167ms 淡入淡出） |
| `FluProgressBar` | 自定义绘制进度条，确定 + 不确定模式 |
| `FluHNavigationView` / `FluVNavigationView` | 自适应导航栏 |
| `FluFrameLessWidget` | 无边框窗口基类（拖拽/缩放/阴影） |
| `FluRoundMenu` | 带子菜单动画的圆角弹出菜单 |
| `FluScintilla` / `FluCodeBox` / `FluTerminalWidget` | 带语法高亮的代码/终端控件 |