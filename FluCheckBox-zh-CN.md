# FluCheckBox（复选框）

> **语言：** [English](FluCheckBox) | 简体中文

## 概述

`FluCheckBox` 是一个 Fluent Design 风格的复选框控件。它继承自 `QCheckBox`，并通过 QSS 自动实现主题感知的样式。复选框允许用户选择多个二值选项的组合。不确定状态（indeterminate）可用于表示选项仅对部分子选项生效。

**基类：** `QCheckBox`

**头文件：** `#include "controls/FluCheckBox.h"`

## 用法

### 基本二态复选框

```cpp
#include "controls/FluCheckBox.h"

// 创建一个带标签的二态复选框
auto checkBox = new FluCheckBox("我接受条款", this);
checkBox->move(50, 50);

// 连接 toggled 信号
connect(checkBox, &QCheckBox::toggled, this, [](bool checked) {
    qDebug() << "是否选中:" << checked;
});
```

### 三态复选框（不确定状态）

```cpp
#include "controls/FluCheckBox.h"

auto checkBox = new FluCheckBox("全选所有项目", this);
checkBox->setTristate(true);
checkBox->setCheckState(Qt::PartiallyChecked);

// 使用 stateChanged 处理三种状态
connect(checkBox, &QCheckBox::stateChanged, this, [](int state) {
    switch (state) {
        case Qt::Unchecked:        qDebug() << "未选中"; break;
        case Qt::PartiallyChecked: qDebug() << "不确定"; break;
        case Qt::Checked:          qDebug() << "已选中"; break;
    }
});
```

### 响应状态变化

```cpp
auto checkBox = new FluCheckBox("启用通知", this);

connect(checkBox, &QCheckBox::stateChanged, this, [=](int state) {
    bool enabled = (state == Qt::Checked);
    // 应用设置...
});
```

## API

`FluCheckBox` 继承自 `QCheckBox`，所有 `QCheckBox` API 均可用。该类自身仅新增：

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluCheckBox(QWidget* parent = nullptr)` | 创建一个空复选框。 |
| `FluCheckBox(const QString& text, QWidget* parent = nullptr)` | 创建一个带标签文本的复选框。 |

### 继承的关键方法（来自 QCheckBox）

| 方法 | 说明 |
|------|------|
| `bool isChecked() const` | 返回复选框是否被选中。 |
| `void setChecked(bool checked)` | 设置选中状态。 |
| `bool isTristate() const` | 返回是否为三态模式。 |
| `void setTristate(bool tristate)` | 启用/禁用三态模式。 |
| `Qt::CheckState checkState() const` | 返回当前选中状态。 |
| `void setCheckState(Qt::CheckState state)` | 设置选中状态。 |
| `QString text() const` | 返回标签文本。 |
| `void setText(const QString& text)` | 设置标签文本。 |
| `bool isEnabled() const` | 返回复选框是否可用。 |
| `void setEnabled(bool enabled)` | 启用或禁用复选框。 |

### 继承的信号（来自 QCheckBox）

| 信号 | 说明 |
|------|------|
| `void stateChanged(int state)` | 选中状态改变时发射。 |
| `void toggled(bool checked)` | 复选框切换时发射。 |
| `void clicked(bool checked)` | 复选框被单击时发射。 |

### 主题集成

`FluCheckBox` 在构造时连接到 `FluThemeUtils::themeChanged` 信号，应用程序主题变化时自动重新加载其 QSS（`FluCheckBox.qss`），无需手动干预。

## 样式 / QSS

`FluCheckBox` 的样式通过 `FluCheckBox.qss` 文件提供，共有三套主题：`light`、`dark` 和 `atomOneDark`。

关键 QSS 选择器和属性（light 主题）：

```css
/* 基本尺寸 */
QCheckBox {
    min-height: 24px;
    max-height: 24px;
}

/* 指示器（复选框方块） */
QCheckBox::indicator {
    width: 14px;
    height: 14px;
    border-radius: 3px;
    border: 1px solid rgb(133, 133, 133);
    background-color: rgb(237, 237, 237);
}

/* 选中状态 */
QCheckBox::indicator:checked {
    background-color: rgb(0, 90, 158);
    border: 1px solid rgb(0, 90, 158);
    image: url("../res/ControlResImages/CheckBox-White.png");
}

/* 不确定状态 */
QCheckBox::indicator:indeterminate {
    background-color: rgb(0, 90, 158);
    border: 1px solid rgb(0, 90, 158);
    image: url("../res/ControlResImages/CheckboxIndeterminate-White.png");
}

/* 禁用状态 */
QCheckBox::indicator:disabled {
    border: 1px solid rgb(187, 187, 187);
    background-color: rgb(200, 200, 200);
}
```

支持的伪状态：`:hover`、`:pressed`、`:checked`、`:pressed:checked`、`:indeterminate`、`:disabled`。

## 注意事项

- `FluCheckBox` 是 `QCheckBox` 的轻量包装——除构造函数外不添加新的公开 API。所有标准 `QCheckBox` 功能（三态、选中状态等）均可正常使用。
- QSS 文件从主题目录加载（如 `stylesheet/light/FluCheckBox.qss`），在构造时及每次主题切换时重新加载。
- 使用三态模式时，优先使用 `stateChanged(int)` 信号而非 `toggled(bool)`，因为后者无法区分未选中和不确定状态。
- 主题色（light 主题中为 `rgb(0, 90, 158)`）在 QSS 中定义，随主题不同而变化。
- 如需从互斥选项中选择，请使用 `FluRadioButton`。
