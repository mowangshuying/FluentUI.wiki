# FluLineEdit（单行输入框）

> **语言：** [English](FluLineEdit) | 简体中文

## 概述

`FluLineEdit` 是继承自 `QLineEdit` 的单行文本输入控件，新增了 WinUI 3 风格的焦点指示器（获得焦点时通过 `paintEvent` 绘制底部强调色横条），并且会在全局主题切换时自动加载对应的 QSS 样式表。

它完整支持 `QLineEdit` 的全部能力——占位符文本、输入校验器、回显模式、输入掩码等，同时应用 Fluent Design 视觉风格。

## 用法

### 基本用法

```cpp
#include "controls/FluLineEdit.h"

auto lineEdit = new FluLineEdit(this);
lineEdit->setFixedSize(240, 30);
lineEdit->setPlaceholderText(tr("请输入您的姓名"));
```

### 配合校验器使用

```cpp
auto intEdit = new FluLineEdit(this);
intEdit->setFixedWidth(200);
intEdit->setPlaceholderText(tr("仅允许数字"));
intEdit->setValidator(new QIntValidator(0, 100, intEdit));

// 使用继承自 QLineEdit 的信号
connect(intEdit, &QLineEdit::textChanged, this, [](const QString& text) {
    qDebug() << "数值:" << text;
});
```

### 获取文本

`FluLineEdit` 直接继承 `QLineEdit`，因此所有标准访问方式均可使用：

```cpp
QString name = lineEdit->text();
lineEdit->setText("Hello");
lineEdit->clear();
lineEdit->setReadOnly(true);
```

## API

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluLineEdit(QWidget* parent = nullptr)` | 构造带有 Fluent 样式的单行输入框。 |

### 继承自 QLineEdit

`FluLineEdit` 没有引入新的公开方法。它暴露了完整的 `QLineEdit` API，包括：

| 方法 / 信号 | 说明 |
|-------------|------|
| `text()`、`setText()`、`clear()` | 获取/设置当前文本。 |
| `placeholderText()`、`setPlaceholderText()` | 空状态下的提示文本。 |
| `setReadOnly(bool)` | 禁用用户输入，但保持选中功能。 |
| `setValidator(const QValidator*)` | 限制输入，如 `QIntValidator`、`QRegExpValidator`。 |
| `setEchoMode(EchoMode)` | `Normal`、`Password`、`NoEcho`、`PasswordEchoOnEdit`。 |
| `setMaxLength(int)` | 限制最大字符数。 |
| `textChanged(const QString&)` | 文本变化时发射的信号。 |
| `editingFinished()` | 按下 Enter/Return 或失去焦点时发射。 |
| `returnPressed()` | 按下 Enter/Return 时发射。 |

### 重写方法

| 方法 | 用途 |
|------|------|
| `paintEvent(QPaintEvent*)` | 控件获得焦点时绘制底部强调色指示条。 |

## 样式 / QSS

`FluLineEdit.qss` 随主题自动加载（通过 `FluStyleSheetUtils::setQssByFileName`）。QSS 定义了以下选择器：

| 选择器 | 视觉效果 |
|--------|----------|
| `FluLineEdit` | 4px 圆角，1px 边框（底边更深），主题色背景。 |
| `FluLineEdit:hover` | 微调背景色。 |
| `FluLineEdit:focus` | 2px 强调色底边框（QSS + `paintEvent` 指示条）。 |
| `FluLineEdit:disabled` | 淡化文本/边框/背景。 |

获得焦点时的底部动画指示条由 `FluStyleSheetUtils::drawBottomLineIndicator` 在 `paintEvent` 中程序化绘制，不通过 QSS 实现。

## 注意事项

- `FluLineEdit` 是 `QLineEdit` 的轻量封装；只在需要 Fluent 主题集成时才优先使用它，普通用途的 `QLineEdit` 也可正常工作。
- 底部强调色边框仅在获得焦点时绘制，符合 WinUI 3 的视觉行为。
- 自动建议输入变体请参见 [`FluAutoSuggestBox`](FluAutoSuggestBox-zh-CN)；密码输入请参见 [`FluPasswordBox`](FluPasswordBox-zh-CN)。
