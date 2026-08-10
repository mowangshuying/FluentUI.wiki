# FluInfoBar（信息栏）

> **语言：** [English](FluInfoBar) | 简体中文

## 概述

`FluInfoBar` 是一个 WinUI 3 风格的信息横幅，支持两种形态：**持久（内联）横幅**，可嵌入布局并保持常驻；以及 **toast（自动消失）**，出现后经过一段时间自动隐藏。它显示图标、可选标题、消息文本和可选的关闭按钮。

**基类：** `FluWidget`
**头文件：** `#include "controls/FluInfoBar.h"`

主要特性：
- **严重级别：** `Informational`、`Success`、`Warning`、`Error`——每种级别驱动对应的图标、强调色与主题 QSS。
- **持久 / 内联模式：** 将横幅加入布局；它保持打开（淡入）直到被关闭。
- **Toast 模式：** 通过 `FluInfoBarMgr`（或直接使用）使横幅在可配置的时长后自动消失。
- **开/关动画：** 打开时淡入（约 200 ms OutCubic），关闭时淡出（约 250 ms）。
- **左侧 4px 强调色竖条：** 在 `paintEvent` 中自绘，裁剪到圆角背景内，颜色随严重级别与主题变化。
- **主题感知：** 为 Light / Dark / AtomOneDark 三主题加载 `FluInfoBar.qss`，并在 `onThemeChanged()` 时重载。
- 关闭按钮会发射 `closeRequested()` 并隐藏横幅。

## 用法

### 持久（内联）横幅，嵌入布局

```cpp
#include "controls/FluInfoBar.h"

auto infoBar = new FluInfoBar(FluInfoBarSeverity::Informational, parentWidget);
infoBar->setTitle("Information");
infoBar->setMessage("This is an informational message.");
infoBar->setIsOpen(true);
infoBar->setIsClosable(true);
layout->addWidget(infoBar);
```

### 通过 FluInfoBarMgr 显示 toast（自动消失）

```cpp
#include "controls/FluInfoBarMgr.h"

// 顶部居中（默认）toast
FluInfoBarMgr::showInfoBar(window(), FluInfoBarSeverity::Success, "Operation completed.");

// 可选 position 参数：FluInfoBarPosition::TopCenter（默认）或 BottomRight
FluInfoBarMgr::showInfoBar(window(), FluInfoBarSeverity::Warning, "Be careful.", true, FluInfoBarPosition::BottomRight);
```

### 不经过管理器，直接使用 toast

```cpp
auto toast = new FluInfoBar(FluInfoBarSeverity::Error, window());
toast->setMessage("An error occurred.");
toast->setFixedWidth(270);
toast->setIsOpen(true);
toast->setDisappearDuration(3000);
toast->disappear();
```

## API

### 枚举 — `FluInfoBarSeverity`

| 值 | 说明 |
|---|---|
| `Informational` | 信息图标，蓝色强调。 |
| `Success` | 对勾图标，绿色强调。 |
| `Warning` | 警告图标，琥珀色强调。 |
| `Error` | 错误图标，红色强调。 |

### 构造函数

| 签名 | 说明 |
|---|---|
| `FluInfoBar(FluInfoBarSeverity severity = FluInfoBarSeverity::Informational, QWidget* parent = nullptr)` | 以指定严重级别和父对象创建信息栏。 |

### 公开方法

| 方法 | 说明 |
|---|---|
| `FluInfoBarSeverity severity() const` | 获取当前严重级别。 |
| `void setSeverity(FluInfoBarSeverity severity)` | 更改严重级别；更新图标、强调色与 QSS 属性选择器。 |
| `QString title() const` | 获取标题文本。 |
| `void setTitle(const QString& title)` | 设置标题文本。标题为空时自动隐藏标题行。 |
| `QString message() const` | 获取消息文本。 |
| `void setMessage(const QString& message)` | 设置消息文本。 |
| `bool isOpen() const` | 当前是否为打开状态。 |
| `void setIsOpen(bool isOpen)` | 打开（淡入）或关闭（淡出）横幅。 |
| `bool isClosable() const` | 是否显示关闭按钮。 |
| `void setIsClosable(bool isClosable)` | 显示或隐藏关闭按钮。 |
| `void setDisappearDuration(int disappearDuration)` | 设置自动消失延时（毫秒，toast 模式）。 |
| `void disappear()` | 启动自动消失定时器；到时长后横幅淡出。 |

### 信号

| 信号 | 说明 |
|---|---|
| `isOpenChanged(bool isOpen)` | 打开状态变化时发射。 |
| `closeRequested()` | 点击关闭按钮或 toast 淡出完成时发射（用于让管理器移除/删除它）。 |

### 槽

| 槽 | 说明 |
|---|---|
| `onThemeChanged()` | 重载主题 QSS 并刷新图标/严重级别视觉。由 `FluThemeUtils::themeChanged` 调用。 |

## FluInfoBarMgr（toast 管理器）

`FluInfoBarMgr` 是单例管理器，在父窗口上堆叠 toast 横幅，并通过平滑滑动动画定位。

**位置枚举 — `FluInfoBarPosition`：**

| 值 | 说明 |
|---|---|
| `TopCenter` | 从父窗口顶部居中向下堆叠（**默认**）。 |
| `BottomRight` | 从父窗口右下角向上堆叠。 |

**静态方法：**

| 签名 | 说明 |
|---|---|
| `static FluInfoBarMgr* getInstance()` | 获取单例实例。 |
| `static void showInfoBar(QWidget* parentWidget, FluInfoBarSeverity severity, QString text, bool isCloseable = true, FluInfoBarPosition position = FluInfoBarPosition::TopCenter)` | 在 *parentWidget* 上创建并显示一个 toast。设置固定宽度 270 px；横幅自动消失（约 800 ms）并由管理器移除/删除。 |

## 样式 / QSS

`FluInfoBar` 在构造时加载主题对应的 **`FluInfoBar.qss`**，并在 `onThemeChanged()` 时重载。严重级别样式通过动态属性选择器 `FluInfoBar[severity="Informational"]`（以及 `Success` / `Warning` / `Error`）结合子控件选择器 `#iconLabel`、`#titleLabel`、`#messageLabel`、`#closeBtn` 应用。

左侧 **4 px 强调色竖条** 在 `paintEvent` 中绘制（非 QSS），颜色按主题解析的严重级别色：

| 严重级别 | 浅色强调 | 暗色 / AtomOneDark 强调 |
|---|---|---|
| Informational | `rgb(0, 90, 158)` | `rgb(118, 185, 237)` |
| Success | `rgb(15, 123, 15)` | `rgb(108, 203, 95)` |
| Warning | `rgb(157, 93, 0)` | `rgb(252, 225, 0)` |
| Error | `rgb(196, 43, 28)` | `rgb(255, 153, 164)` |

```css
/* stylesheet/light/FluInfoBar.qss（节选） */
FluInfoBar[severity="Informational"] {
    background-color: rgb(243, 249, 255);
    border: 1px solid rgb(205, 226, 244);
    border-radius: 6px;
}

#iconLabel[severity="Informational"] {
    background-color: rgb(0, 90, 158);
    border-radius: 12px;
    color: white;
}

#titleLabel[severity="Informational"] {
    color: rgb(19, 62, 100);
    font-weight: 600;
}
```

自定义方式：覆盖 QSS 文件，或调用 `FluStyleSheetUtils::setQssByFileName()` 传入自定义路径。

## 样式 / 布局说明

- 默认**最小宽度**为 **320 px**；横幅使用 `Expanding` 水平尺寸策略。
- 在 toast 模式下，`FluInfoBarMgr` 设置**固定宽度 270 px**。
- 标题为空时，标题行**自动隐藏**。
- 关闭按钮是 28×28 的扁平按钮，使用 Segoe Fluent Icon 字形；当 `setIsClosable(false)` 时隐藏。

## 注意事项

1. **开/关动画** -- `setIsOpen(true)` 使横幅在约 200 ms（OutCubic）内淡入；`setIsOpen(false)` 在约 250 ms（InOutCubic）内淡出。淡入淡出由 `opacity` `Q_PROPERTY` 驱动。
2. **Toast 生命周期** -- 当 toast 淡出完成时发射 `closeRequested()`；`FluInfoBarMgr` 随后移除并 `deleteLater()` 该横幅。若直接构建 toast（不经过管理器），需自行负责释放。
3. **关闭按钮** -- 点击时发射 `closeRequested()` 并调用 `setIsOpen(false)`。
4. **主题切换** -- 横幅监听 `FluThemeUtils::themeChanged`，在主题变化时重载 QSS 与图标字形。
5. **相关控件** -- `FluInfoBarMgr`（toast）是用于堆叠临时横幅的便捷层；持久、布局内嵌的横幅请直接使用 `FluInfoBar`。