# FluRadioButton（单选按钮）

> **语言：** [English](FluRadioButton) | 简体中文

## 概述

`FluRadioButton` 是一个 Fluent Design 风格的单选按钮控件。它继承自 `QRadioButton`，并通过 QSS 自动实现主题感知的样式。单选按钮用于让用户从互斥的相关选项中选择一项，通常放置在 `FluVRadioGroupBox` 或 `FluHRadioGroupBox` 分组控件中。

**基类：** `QRadioButton`

**头文件：** `#include "controls/FluRadioButton.h"`

## 用法

### 基本单选按钮组（垂直排列）

```cpp
#include "controls/FluRadioButton.h"
#include "controls/FluVRadioGroupBox.h"

// 创建垂直排列的单选按钮分组框
auto* groupBox = new FluVRadioGroupBox("选项", this);
groupBox->move(50, 50);

auto btn1 = new FluRadioButton("选项 1", groupBox);
auto btn2 = new FluRadioButton("选项 2", groupBox);
auto btn3 = new FluRadioButton("选项 3", groupBox);

groupBox->addRadioButton(btn1);
groupBox->addRadioButton(btn2);
groupBox->addRadioButton(btn3);
```

### 水平排列的单选按钮组

```cpp
#include "controls/FluRadioButton.h"
#include "controls/FluHRadioGroupBox.h"

auto* hGroup = new FluHRadioGroupBox("背景", this);

auto btn1 = new FluRadioButton("绿色", hGroup);
auto btn2 = new FluRadioButton("黄色", hGroup);
auto btn3 = new FluRadioButton("白色", hGroup);

hGroup->addRadioButton(btn1);
hGroup->addRadioButton(btn2);
hGroup->addRadioButton(btn3);
```

### 响应选择变化

```cpp
auto* group = new FluHRadioGroupBox("边框");
auto btn1 = new FluRadioButton("绿色", group);
auto btn2 = new FluRadioButton("黄色", group);
auto btn3 = new FluRadioButton("白色", group);
group->addRadioButton(btn1);
group->addRadioButton(btn2);
group->addRadioButton(btn3);

connect(btn1, &FluRadioButton::toggled, [=]() { /* 应用绿色边框 */ });
connect(btn2, &FluRadioButton::toggled, [=]() { /* 应用黄色边框 */ });
connect(btn3, &FluRadioButton::toggled, [=]() { /* 应用白色边框 */ });
```

### 配合 QButtonGroup 使用（手动分组）

```cpp
#include <QButtonGroup>

auto* buttonGroup = new QButtonGroup(this);
auto btn1 = new FluRadioButton("小", this);
auto btn2 = new FluRadioButton("中", this);
auto btn3 = new FluRadioButton("大", this);

buttonGroup->addButton(btn1);
buttonGroup->addButton(btn2);
buttonGroup->addButton(btn3);

btn1->move(50, 50);
btn2->move(50, 80);
btn3->move(50, 110);
```

## API

`FluRadioButton` 继承自 `QRadioButton`，所有 `QRadioButton` / `QAbstractButton` API 均可用。该类自身仅新增：

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluRadioButton(QWidget* parent = nullptr)` | 创建一个空单选按钮。 |
| `FluRadioButton(const QString& text, QWidget* parent = nullptr)` | 创建一个带标签文本的单选按钮。 |

### 公开槽函数

| 槽函数 | 说明 |
|--------|------|
| `void onThemeChanged()` | 主题切换时重新加载 QSS。通过信号连接自动调用。 |

### 继承的关键方法（来自 QRadioButton / QAbstractButton）

| 方法 | 说明 |
|------|------|
| `bool isChecked() const` | 返回按钮是否被选中。 |
| `void setChecked(bool checked)` | 设置选中状态（选中该按钮）。 |
| `QString text() const` | 返回标签文本。 |
| `void setText(const QString& text)` | 设置标签文本。 |
| `bool isEnabled() const` | 返回按钮是否可用。 |
| `void setEnabled(bool enabled)` | 启用或禁用按钮。 |

### 继承的信号（来自 QAbstractButton）

| 信号 | 说明 |
|------|------|
| `void toggled(bool checked)` | 按钮切换状态时发射。 |
| `void clicked(bool checked)` | 按钮被单击时发射。 |
| `void pressed()` | 按钮被按下时发射。 |
| `void released()` | 按钮被释放时发射。 |

### 辅助类：单选按钮分组框

FluentUI 提供了两个分组框辅助类，用于排列单选按钮：

- **`FluVRadioGroupBox`** — 垂直排列单选按钮，继承自 `QGroupBox`。
- **`FluHRadioGroupBox`** — 水平排列单选按钮，继承自 `QGroupBox`。

两者均提供：

| 方法 | 说明 |
|------|------|
| `FluVRadioGroupBox(QWidget* parent)` / `FluHRadioGroupBox(QWidget* parent)` | 创建无标题分组框。 |
| `FluVRadioGroupBox(QString title, QWidget* parent)` / `FluHRadioGroupBox(QString title, QWidget* parent)` | 创建带标题的分组框。 |
| `void addRadioButton(FluRadioButton* radioButton)` | 将单选按钮添加到分组中（启用互斥选择）。 |

## 样式 / QSS

`FluRadioButton` 的样式通过 `FluRadioButton.qss` 文件提供，共有三套主题。

关键 QSS 选择器和属性（light 主题）：

```css
/* 基本尺寸 */
QRadioButton {
    min-height: 22px;
    max-height: 22px;
}

/* 指示器（圆圈） */
QRadioButton::indicator {
    width: 16px;
    height: 16px;
    border-radius: 9px;
    border: 1px solid rgb(138, 138, 138);
    background-color: rgb(237, 237, 237);
}

/* 选中状态 */
QRadioButton::indicator:checked {
    background-color: rgb(0, 90, 158);
    border: 1px solid rgb(0, 90, 158);
    image: url("../res/ControlResImages/RadioButton-White.png");
}

/* 禁用状态 */
QRadioButton:disabled {
    color: rgb(157, 157, 157);
}

QRadioButton::indicator:disabled {
    border: 1px solid rgb(229, 229, 229);
    background-color: rgb(245, 245, 245);
}
```

支持的伪状态：`:hover`、`:pressed`、`:checked`、`:checked:hover`、`:checked:pressed`、`:disabled`。

## 注意事项

- `FluRadioButton` 是 `QRadioButton` 的轻量包装——主要新增功能是自动 QSS 主题支持。
- **互斥选择：** 当单选按钮放置在 `FluVRadioGroupBox` 或 `FluHRadioGroupBox` 内时自动互斥（内部使用 `QButtonGroup`）。你也可以使用 `QButtonGroup` 来实现自定义布局。
- 垂直布局使用 `FluVRadioGroupBox`，水平布局使用 `FluHRadioGroupBox`。
- 要检测选中了哪个选项，可以连接每个单选按钮的 `toggled(bool)` 信号，或连接 `QButtonGroup::buttonClicked(QAbstractButton*)`。
- 如需选择多个独立选项，请使用 `FluCheckBox`。
- `onThemeChanged()` 槽函数为 public，允许在需要时手动调用。
