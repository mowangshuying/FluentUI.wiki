# FluToolTip（提示气泡）

> **语言：** [English](FluToolTip) | 简体中文

## 概述

`FluToolTip` 是一个轻量级悬浮提示控件，在用户鼠标悬停到目标控件上时显示简短的描述文字。它遵循 WinUI 3 设计规范：圆角、半透明背景、淡入淡出动画，并自动限制在屏幕可用区域内。

**基类：** `QWidget`
**头文件：** `#include "controls/FluToolTip.h"`

主要特性：
- 使用 `Qt::ToolTip` 窗口标志（始终置顶、不获取焦点、背景透明）。
- 鼠标悬停 **1 000 ms** 后显示。
- 显示 **5 000 ms** 后自动隐藏。
- 淡入淡出动画时长：**167 ms**（OutCubic 缓动曲线）。
- 最大宽度 **320 px**，文字通过 `Qt::TextWordWrap` 自动换行。
- 自动重定位，确保始终在屏幕可见区域内。

## 用法

### 基本单行提示

```cpp
#include "controls/FluToolTip.h"
#include "controls/FluPushButton.h"

auto btn = new FluPushButton(tr("Hover me"), parentWidget);
btn->move(50, 30);

// 静态工厂方法：parent、target、文本、放置位置（默认 Bottom）
FluToolTip::setToolTip(parentWidget, btn, "This is a tooltip.");
```

### 多行提示

```cpp
auto btn = new FluPushButton(tr("Hover for details"), parentWidget);
btn->move(50, 30);

FluToolTip::setToolTip(parentWidget, btn,
                       "This tooltip spans multiple lines\n"
                       "to show how longer descriptions\n"
                       "are displayed gracefully.");
```

### 指定放置方向

```cpp
auto topBtn   = new FluPushButton(tr("Top"),   parentWidget);
auto leftBtn  = new FluPushButton(tr("Left"),  parentWidget);
auto rightBtn = new FluPushButton(tr("Right"), parentWidget);

FluToolTip::setToolTip(parentWidget, topBtn,   "按钮上方", FluToolTip::Placement::Top);
FluToolTip::setToolTip(parentWidget, leftBtn,  "按钮左侧", FluToolTip::Placement::Left);
FluToolTip::setToolTip(parentWidget, rightBtn, "按钮右侧", FluToolTip::Placement::Right);
```

### 运行时修改位置和文本

```cpp
FluToolTip* tip = FluToolTip::setToolTip(parentWidget, btn, "动态提示");
// 稍后修改…
tip->setPlacement(FluToolTip::Placement::Top);
tip->setText("更新后的文本");
```

### 手动控制显示/隐藏

```cpp
FluToolTip* tip = FluToolTip::setToolTip(parentWidget, btn, "手动控制");
tip->showToolTip();   // 立即显示（跳过悬停延迟）
tip->hideToolTip();   // 淡出并隐藏
```

## API

### 枚举 — `FluToolTip::Placement`

| 值 | 说明 |
|---|---|
| `Top` | 目标正上方居中 |
| `TopLeft` | 目标左上方 |
| `TopRight` | 目标右上方 |
| `Bottom` | 目标正下方居中（**默认**） |
| `BottomLeft` | 目标左下方 |
| `BottomRight` | 目标右下方 |
| `Left` | 目标左侧垂直居中 |
| `Right` | 目标右侧垂直居中 |

### 静态方法

| 签名 | 说明 |
|---|---|
| `static FluToolTip* setToolTip(QWidget* parent, QWidget* target, const QString& text, Placement placement = Placement::Bottom)` | 创建附加到 *target* 的提示气泡，返回实例指针（由 *parent* 的对象树管理）。若 *parent* 或 *target* 为 `nullptr` 则返回 `nullptr`。 |

### 公开方法

| 方法 | 说明 |
|---|---|
| `void setText(const QString& text)` | 设置提示文本，自动调整尺寸并重定位。 |
| `QString getText() const` | 获取当前提示文本。 |
| `void setPlacement(Placement placement)` | 更改相对于目标控件的显示位置。 |
| `Placement getPlacement() const` | 获取当前放置位置。 |
| `void showToolTip()` | 立即显示提示（带淡入动画）。 |
| `void hideToolTip()` | 淡出并隐藏提示。 |
| `void setOpacity(double opacity)` | 设置不透明度（由淡入淡出动画内部使用）。 |
| `double getOpacity() const` | 获取当前不透明度。 |

### Qt 属性

| 属性 | 类型 | 说明 |
|---|---|---|
| `opacity` | `double` | 驱动淡入淡出动画的 `QPropertyAnimation` 属性。 |

## 样式 / QSS

`FluToolTip` 在构造和主题切换时自动加载 `FluToolTip.qss`。

**浅色主题：**
```css
FluToolTip {
    background-color: #F7F7F7;
    color: rgba(0, 0, 0, 226);
    border: 1px solid rgba(0, 0, 0, 40);
    border-radius: 4px;
    font-size: 12px;
    padding: 6px 9px 8px 9px;
}
```

**暗色主题：**
```css
FluToolTip {
    background-color: #2C2C2C;
    color: #FFFFFF;
    border: 1px solid rgba(0, 0, 0, 51);
    border-radius: 4px;
    font-size: 12px;
    padding: 6px 9px 8px 9px;
}
```

**AtomOneDark 主题：**
```css
FluToolTip {
    background-color: #252525;
    color: #E0E0E0;
    border: 1px solid rgb(71, 74, 79);
    border-radius: 4px;
    font-size: 12px;
    padding: 6px 9px 8px 9px;
}
```

如需自定义，可覆盖 QSS 文件或使用 `FluStyleSheetUtils::setQssByFileName()` 加载自定义样式表。

## 注意事项

1. **生命周期** — 提示气泡由 *parent* 的 Qt 对象树管理，**不要**手动 `delete`。当 *target* 控件被销毁时，提示气泡自动清除对其引用。
2. **事件过滤器** — `FluToolTip` 在 target 上安装事件过滤器，监听 `HoverEnter`、`HoverLeave`、`MouseButtonPress`、`Hide`、`Resize`、`Move` 事件。析构时自动移除。
3. **屏幕边界保护** — 如果默认 Bottom 位置会超出屏幕底部，提示气泡自动翻转到目标上方。水平位置在所有情况下都被限制在屏幕边界内。
4. **最大宽度** — 提示气泡宽度上限 320 px，超长文本自动换行。
5. **鼠标点击关闭** — 在目标控件上按下鼠标键会立即隐藏提示气泡。
6. **无信号** — `FluToolTip` 不发射任何信号，所有交互通过 target 控件上的事件过滤器驱动。
