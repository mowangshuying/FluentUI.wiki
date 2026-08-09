# FluPushButton（按钮）

> **语言：** [English](FluPushButton) | 简体中文

## 概述

`FluPushButton` 是 Fluent Design 风格的标准按钮控件，直接继承自 `QPushButton`，在此基础上增加了：

- 自动加载主题感知的 QSS（Light / Dark / AtomOneDark 各有一份 `FluPushButton.qss`）。
- `pill` 布尔属性：通过 QSS 属性选择器 `[pill=true]` 在默认 4 px 圆角与全圆角"药丸"形状之间切换。
- 自动响应 `FluThemeUtils::themeChanged` 信号以切换样式。

构造时默认固定尺寸为 **200 × 30 px**（可用 `setFixedSize()` 覆盖）。

## 用法

### 基本文字按钮

```cpp
#include "controls/FluPushButton.h"

auto btn = new FluPushButton(this);
btn->setText("标准 XAML 按钮");
```

### 构造时指定文字

```cpp
auto btn = new FluPushButton("点击我", this);
```

### 药丸（全圆角）按钮

```cpp
auto btn = new FluPushButton("药丸按钮", this);
btn->setPill(true);
```

### 连接点击信号（继承自 QPushButton）

```cpp
auto btn = new FluPushButton("保存", this);
connect(btn, &FluPushButton::clicked, this, []() {
    qDebug() << "按钮被点击！";
});
```

### 禁用按钮

```cpp
btn->setEnabled(false);
```

## API

### 构造函数

| 签名 | 说明 |
|---|---|
| `FluPushButton(QWidget *parent = nullptr)` | 创建默认按钮（200 × 30 px）。 |
| `FluPushButton(const QString &text, QWidget *parent = nullptr)` | 创建带指定文字的按钮。 |

### 属性

| 属性 | 类型 | 访问方式 | 说明 |
|---|---|---|---|
| `pill` | `bool` | `getPill()` / `setPill(bool)` | 为 `true` 时按钮使用全圆角药丸形状。默认：`false`。 |

### 信号（继承自 QPushButton）

| 信号 | 说明 |
|---|---|
| `clicked(bool checked = false)` | 按钮被点击时发射。 |
| `pressed()` | 按钮被按下时发射。 |
| `released()` | 按钮被释放时发射。 |
| `toggled(bool checked)` | 可勾选按钮状态改变时发射。 |

### 常用继承方法

| 方法 | 说明 |
|---|---|
| `setText(const QString &text)` | 设置按钮文字。 |
| `setEnabled(bool enabled)` | 启用或禁用按钮。 |
| `setFixedSize(int w, int h)` | 覆盖默认的 200 × 30 尺寸。 |
| `setIcon(const QIcon &icon)` | 设置按钮图标。 |
| `setCheckable(bool checkable)` | 将按钮设为可勾选模式。 |

### 内部槽函数

| 槽 | 说明 |
|---|---|
| `onThemeChanged()` | 在 `FluThemeUtils::themeChanged` 发射时自动调用，重新加载 QSS。 |

## 样式 / QSS

`FluPushButton` 在构造时及主题切换时自动加载 `FluPushButton.qss`。QSS 文件位于 `stylesheet/{light,dark,atomOneDark}/FluPushButton.qss`。

主要 QSS 状态：

| 状态 | 选择器 |
|---|---|
| 默认 | `FluPushButton { ... }` |
| 药丸形状 | `FluPushButton[pill=true] { border-radius: 15px; }` |
| 悬停 | `FluPushButton:hover { ... }` |
| 按下 | `FluPushButton:pressed { ... }` |
| 禁用 | `FluPushButton:disabled { ... }` |

主题切换由 `FluThemeUtils::setTheme(FluTheme)` 驱动，该函数会发射 `themeChanged(FluTheme)` 信号。按钮在构造函数中连接此信号并自动重新加载对应的 QSS 文件。

## 注意事项

- 构造时已设定默认固定尺寸（200 × 30），如需更改请在构造后调用 `setFixedSize()`。
- `FluPushButton` 继承自 `QPushButton`，所有标准 Qt 按钮功能（可勾选、自动默认、快捷键等）均可正常使用。
- 不要手动调用 `onThemeChanged()`——它已通过全局主题信号自动连接。
- 如需强调色（Accent）按钮，请使用 `FluStyleButton`（Gallery 中有独立展示）。
- 如需带有图形（Pixmap）图标的按钮，请使用 `FluGraphicalButton`。
- `pill` 属性会触发 QSS 属性选择器变更，样式引擎会自动调用 `style()->polish()` 刷新外观。
