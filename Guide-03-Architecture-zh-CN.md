# 架构与关键模式

> **语言：** [English](Guide-03-Architecture) | 简体中文

## 类层次

- **`FluWidget`** 是多数控件的基础类（最终派生自 `QWidget`）。
- 无边框窗口基类：
  - `FluFrameLessWidget` — 经典无边框窗口路径
  - `FluWindowKitWidget` — windowkit 无边框路径（来自 qwindowkit 集成）
- 其余控件直接派生自 `QWidget` / `QPushButton` / `QProgressBar` 等，遵循 `Flu*` 前缀命名。

## 主题系统

- `FluThemeUtils` 保存当前 `FluTheme`（`Light`、`Dark`、`AtomOneDark`）。
- `FluThemeUtils::setTheme()` 发射 `themeChanged` 信号；控件连接该信号并重新应用样式。
- 控件通过 `FluStyleSheetUtils::setQssByFileName("FluXxx.qss", widget, theme)` 加载对应主题的 QSS，文件从 `stylesheet/<theme>/FluXxx.qss` 解析，并通过批量更新机制去重合并。
- 运行时主题也可通过 `config/config.ini` 设置（默认 `AtomOneDark`）。

## 关键模式

```cpp
// 1. 构造时 + 主题切换时加载样式
FluFoo::FluFoo(QWidget* parent) : FluWidget(parent) {
    onThemeChanged();
    connect(FluThemeUtils::getUtils(), &FluThemeUtils::themeChanged, this, [this](FluTheme) { onThemeChanged(); });
}

void FluFoo::onThemeChanged() {
    FluStyleSheetUtils::setQssByFileName("FluFoo.qss", this, FluThemeUtils::getUtils()->getTheme());
}
```

```cpp
// 2. 通过属性选择器切换 QSS 状态
// FluToggleButton 使用:  FluToggleButton[toggled=true]  /  [toggled=false]
void FluToggleButton::setToggled(bool toggled) {
    if (m_isToggled == toggled) return;
    m_isToggled = toggled;
    setProperty("toggled", m_isToggled);
    style()->polish(this);   // 强制刷新 QSS 属性选择器
    update();
    emit toggledChanged(m_isToggled);
}
```

```cpp
// 3. 自定义绘制动画控件
// 重写 paintEvent()，用 QPropertyAnimation 或 QTimer 驱动重绘
// 例如：FluProgressBar 不确定模式 — 两片错位滑动，2.0s 循环 + 三阶样条缓动
//      FluProgressRing — 3ms QTimer 旋转圆弧
```

```cpp
// 4. 顶层悬浮气泡（tooltip）
// Qt::ToolTip | FramelessWindowHint + WA_ShowWithoutActivating + WA_TranslucentBackground
// QTimer 延迟 + QPropertyAnimation(167ms) 淡入淡出 — 见 FluToolTip
```

## 图标

- `FluAwesomeType`（`FluDef.h`）枚举 Segoe Fluent Icons 字形（2300+）。
- 通过 `res/` 内置的 `Segoe_Fluent_Icons.ttf` 字体渲染。
- 图标按钮、图标文字项组合（如 `FluIconButton`、`FluCommandBar` 图标项、`FluMSNavigationItem`）直接使用它。

## 动画约定

- 过渡动画用 `QPropertyAnimation`（主题淡入、数值过渡等）。
- 循环重绘用 `QTimer`，约 16ms 对应 60fps。
- 与 WinUI 3 对齐的控件应匹配官方时长（如 FluProgressBar 数值/淡入淡出 = **167ms**；不确定模式循环 = **2.0s**）。

## 性能注意

- QSS 绘制驱动的控件应调用 `setTextVisible(false)` 等，避免每次绘制都做昂贵的文本布局。
- 主题批量切换（themeChanged 信号风暴）由 `FluStyleSheetUtils` 的 schedule/apply 机制合并处理。