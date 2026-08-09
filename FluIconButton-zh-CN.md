# FluIconButton（图标按钮）

> **语言：** [English](FluIconButton) | 简体中文

## 概述

`FluIconButton` 是 Fluent Design 风格的图标按钮，直接继承自 `QPushButton`，通过 `FluAwesomeType` 枚举渲染 **Segoe Fluent Icons** 字体图标。主要特点：

- 支持 2300+ Fluent 图标，只需指定 `FluAwesomeType` 枚举值。
- 可选的**双态图标动画**：提供两个图标类型，点击后临时切换到第二个图标，500 ms 后自动恢复。
- `noBorder` 属性：通过 QSS 选择器 `[noBorder=true]` 实现无边框变体。
- 自动加载主题感知 QSS，主题切换时同步刷新图标颜色。

构造时默认固定尺寸 **30 × 30 px**（传入图标类型时）；图标尺寸 **20 × 20 px**。

## 用法

### 单图标按钮

```cpp
#include "controls/FluIconButton.h"

auto btn = new FluIconButton(FluAwesomeType::Wifi, this);
```

### 双态图标按钮（点击时临时切换图标）

```cpp
// 默认显示 Wifi；点击后切换为 Accept，500 ms 后恢复
auto btn = new FluIconButton(FluAwesomeType::Wifi, FluAwesomeType::Accept, this);
```

### 默认构造（无图标）

```cpp
auto btn = new FluIconButton(this);
btn->setType(FluAwesomeType::Settings);
```

### 无边框变体

```cpp
auto btn = new FluIconButton(FluAwesomeType::Delete, this);
btn->setNoBorder(true);
```

### 运行时更换图标

```cpp
btn->setType(FluAwesomeType::Save);       // 设置当前显示图标
btn->setType1(FluAwesomeType::Play);      // 设置主（常态）图标
btn->setType2(FluAwesomeType::Pause);     // 设置副（临时）图标
```

## API

### 构造函数

| 签名 | 说明 |
|---|---|
| `FluIconButton(QWidget *parent = nullptr)` | 创建空图标按钮，需用 `setType()` 分配图标。 |
| `FluIconButton(FluAwesomeType type1, QWidget *parent = nullptr)` | 创建单图标按钮（30 × 30 px）。 |
| `FluIconButton(FluAwesomeType type1, FluAwesomeType type2, QWidget *parent = nullptr)` | 创建双态图标按钮。点击后图标变为 `type2`，500 ms 后恢复为 `type1`。 |

### 方法

| 方法 | 说明 |
|---|---|
| `void setType(FluAwesomeType type)` | 设置当前显示的图标。 |
| `void setType1(FluAwesomeType type)` | 设置主（常态）图标，同时更新当前显示。 |
| `void setType2(FluAwesomeType type)` | 设置副（临时）图标（用于双态模式），同时更新当前显示。 |
| `void setNoBorder(bool isNoBorder)` | 为 `true` 时渲染无边框样式。 |

### 信号（继承自 QPushButton）

| 信号 | 说明 |
|---|---|
| `clicked(bool checked = false)` | 按钮被点击时发射。 |

### 公有槽

| 槽 | 说明 |
|---|---|
| `void onThemeChanged()` | 重新加载 QSS 并使用新主题颜色刷新图标。 |

### 保护成员

| 成员 | 类型 | 说明 |
|---|---|---|
| `m_type` | `FluAwesomeType` | 当前显示的图标类型。 |
| `m_type1` | `FluAwesomeType` | 主图标类型。 |
| `m_type2` | `FluAwesomeType` | 副（临时）图标类型。 |
| `m_penColor` | `QColor` | 图标画笔颜色。 |
| `m_timer` | `QTimer*` | 双态恢复定时器（500 ms）。 |
| `m_isClicked` | `bool` | 点击状态标记。 |

## 样式 / QSS

`FluIconButton` 在构造时及主题切换时自动加载 `FluIconButton.qss`。QSS 文件位于 `stylesheet/{light,dark,atomOneDark}/FluIconButton.qss`。

主要 QSS 状态：

| 状态 | 选择器 |
|---|---|
| 默认 | `FluIconButton { ... }` |
| 悬停 | `FluIconButton:hover { ... }` |
| 无边框 | `FluIconButton[noBorder=true] { border: none; }` |
| 无边框悬停 | `FluIconButton[noBorder=true]:hover { ... }` |
| 禁用 | `FluIconButton:disabled { ... }` |
| 无边框禁用 | `FluIconButton[noBorder=true]:disabled { background-color: transparent; }` |

主题切换由 `FluThemeUtils::setTheme(FluTheme)` 驱动。主题变化时，`onThemeChanged()` 会重新加载 QSS 并以正确主题颜色重新生成图标像素图。

## 注意事项

- `FluIconButton` 继承自 `QPushButton`，**不是** `FluPushButton`。它有独立的 QSS 文件和主题处理逻辑。
- 双态图标切换使用内部 `QTimer`（间隔 500 ms），每次 `clicked` 信号触发时启动。
- 确保传入的 `FluAwesomeType` 值有效，无效枚举值在生成图标像素图时可能导致崩溃。
- 图标尺寸硬编码为 20 × 20 px，按钮的 `iconSize` 设为 `QSize(20, 20)`。
- `noBorder` 属性会触发 `style()->polish()` 以刷新 QSS 属性选择器。
- 如需设置窗口图标或其他基于 QPixmap 的图标，请直接使用 `QPushButton::setIcon(QIcon)` 而非 `setType()`。
