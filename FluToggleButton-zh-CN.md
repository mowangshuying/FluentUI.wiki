# FluToggleButton（切换按钮）

> **语言：** [English](FluToggleButton) | 简体中文

## 概述

`FluToggleButton` 是 Fluent Design 风格的切换（开/关）按钮，继承自 `QPushButton`。与 `QPushButton` 自带的 `checkable` 机制不同，`FluToggleButton` 实现了自有的 `toggled` 状态，通过自定义 QSS 属性选择器 `[toggled=true/false]` 驱动两种截然不同的视觉样式（打开时为强调色，关闭时为标准中性色）。

主要特点：

- 自定义 `toggled` 属性 + QSS 属性选择器，开/关状态有完全独立的视觉表现。
- 每次状态切换发射 `toggledChanged(bool)` 信号。
- 自动加载主题感知 QSS。
- 打开状态使用 Windows 强调色（默认蓝色）+ 白色文字；关闭状态使用标准中性色按钮样式。

默认固定尺寸 **120 × 30 px**。

## 用法

### 基本切换按钮

```cpp
#include "controls/FluToggleButton.h"

auto btn = new FluToggleButton(this);
btn->setText("切换按钮");
```

### 设置初始状态

```cpp
auto btn = new FluToggleButton(this);
btn->setText("已选中");
btn->setToggled(true);
```

### 监听状态变化

```cpp
auto btn = new FluToggleButton(this);
btn->setText("切换我");

auto label = new QLabel("状态：未选中", this);
connect(btn, &FluToggleButton::toggledChanged, this, [=](bool isToggled) {
    label->setText(isToggled ? "状态：已选中" : "状态：未选中");
});
```

### 禁用的切换按钮（保持切换外观）

```cpp
auto btn = new FluToggleButton(this);
btn->setText("已选中且禁用");
btn->setToggled(true);
btn->setEnabled(false);
```

## API

### 构造函数

| 签名 | 说明 |
|---|---|
| `explicit FluToggleButton(QWidget *parent = nullptr)` | 创建初始未切换状态的按钮（120 × 30 px）。 |

### 属性

| 属性 | 类型 | 访问方式 | 说明 |
|---|---|---|---|
| `toggled` | `bool` | `getToggled()` / `setToggled(bool)` | 当前切换状态。同时作为 Q_OBJECT property `toggled` 暴露。 |

### 方法

| 方法 | 说明 |
|---|---|
| `bool getToggled() const` | 返回当前切换状态（`true` = 已切换）。 |
| `void setToggled(bool isToggled)` | 设置切换状态。若值不变则直接返回；否则更新 QSS 属性、重绘并发射 `toggledChanged`。 |

### 信号

| 信号 | 说明 |
|---|---|
| `void toggledChanged(bool isToggled)` | 切换状态发生变化时发射。 |

### 公有槽

| 槽 | 说明 |
|---|---|
| `void onToggled()` | 内部连接到 `clicked()`，翻转切换状态。 |
| `void onThemeChanged()` | 主题切换时重新加载 QSS。 |

### 常用继承方法（来自 QPushButton）

| 方法 | 说明 |
|---|---|
| `setText(const QString &)` | 设置按钮文字。 |
| `setEnabled(bool)` | 启用或禁用按钮；禁用状态有独立的 QSS 样式。 |

## 样式 / QSS

`FluToggleButton` 在构造时及主题切换时自动加载 `FluToggleButton.qss`。QSS 文件位于 `stylesheet/{light,dark,atomOneDark}/FluToggleButton.qss`。

QSS 使用自定义属性 `[toggled=false]` 和 `[toggled=true]` 来应用完全不同的样式：

| 状态 | 选择器 | 视觉效果 |
|---|---|---|
| 关 | `FluToggleButton[toggled=false]` | 中性背景，深色文字 |
| 开 | `FluToggleButton[toggled=true]` | 强调色（蓝色）背景，白色文字 |
| 关悬停 | `FluToggleButton[toggled=false]:hover` | 稍深的中性背景 |
| 开悬停 | `FluToggleButton[toggled=true]:hover` | 稍浅的强调色背景 |
| 关按下 | `FluToggleButton[toggled=false]:pressed` | 扁平化中性背景 |
| 开按下 | `FluToggleButton[toggled=true]:pressed` | 强调色背景，无底边框 |
| 禁用 | `FluToggleButton:disabled` | 淡化文字，褪色背景 |
| 开 + 禁用 | `FluToggleButton[toggled=true]:disabled` | 褪色的强调色背景 |

`setToggled()` 调用 `setProperty("toggled", ...)` 后再调用 `style()->polish(this)` 强制 QSS 引擎重新评估属性选择器。

## 注意事项

- `FluToggleButton` **不使用** `QPushButton::setCheckable(true)`，它独立管理自己的 `toggled` 状态。
- 构造函数中将 `clicked` 信号（继承自 QPushButton）连接到 `onToggled()`，内部调用 `setToggled(!m_isToggled)` 翻转状态。
- `setToggled()` 有保护机制：若新值与当前值相同，直接返回，不发射信号。
- `toggled` 属性通过 `Q_PROPERTY` 注册，若构建了 Python/QML 绑定则可在 QML 中访问。
- 不要混淆 `toggledChanged(bool)` 和 QPushButton 的 `toggled(bool)` —— 它们是不同的信号。使用 `FluToggleButton` 时请使用 `toggledChanged`。
