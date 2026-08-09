# FluPasswordBox（密码输入框）

> **语言：** [English](FluPasswordBox) | 简体中文

## 概述

`FluPasswordBox` 是继承自 `FluWidget` 的单行密码输入控件。它由一个 `QLineEdit`（`Password` 回显模式）和一个眼睛图标的 `QPushButton` 组成——按住按钮可临时显示密码明文，松开后恢复密文。支持自定义掩码字符和全局主题切换。

## 用法

### 基本密码框

```cpp
#include "controls/FluPasswordBox.h"

auto passwordBox = new FluPasswordBox(this);
passwordBox->setFixedWidth(240);
```

### 自定义掩码字符

默认使用平台的密码圆点。`setMaskC` 可强制使用指定 Unicode 码位的字符，`0x2A` 即 `*`：

```cpp
auto passwordBox = new FluPasswordBox(this);
passwordBox->setMaskC(0x2A);   // 显示 '*' 而非平台圆点
passwordBox->setFixedWidth(240);
```

### 禁用控件

```cpp
passwordBox->setEnabled(false);   // 同时禁用输入框和显示按钮
```

## API

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluPasswordBox(QWidget* parent = nullptr)` | 构造含有 `QLineEdit` + 眼睛按钮的密码框。 |

### 公开方法

| 方法 | 说明 |
|------|------|
| `setMaskC(unsigned maskC)` | 通过 Unicode 码位设置密码掩码字符（如 `0x2A` = `*`）。内部通过设置 `QLineEdit` 的 `maskC` 动态属性实现，QSS 以 `lineedit-password-character` 读取。 |
| `setEnabled(bool enabled)` | 启用或禁用输入框和显示按钮。 |
| `eventFilter(QObject*, QEvent*)` | 跟踪输入框的焦点进出（设置 `isFocused` 属性），以及按钮的按下/释放（切换回显模式）。 |

### 公开槽

| 槽 | 说明 |
|---|------|
| `onThemeChanged()` | 刷新眼睛图标并按当前主题重新加载 `FluPasswordBox.qss`。 |

### 动态属性

| 属性 | 类型 | 值 |
|------|------|----|
| `isFocused` | `bool` | 内部线编辑框有焦点时为 `true`，用于 QSS 切换焦点边框样式。 |
| `maskC` | `unsigned` | 通过 `setMaskC` 设置的掩码字符码位，QSS 中以 `QLineEdit[maskC="42"]` 匹配。 |

## 样式 / QSS

`FluPasswordBox.qss` 定义了以下选择器：

| 选择器 | 视觉效果 |
|--------|----------|
| `FluPasswordBox` | 4px 圆角，1px 边框（底边更深），主题色背景，`padding: 2px`。 |
| `FluPasswordBox:hover` | 微调背景色。 |
| `FluPasswordBox[isFocused=true]` | 2px 强调色底边框。 |
| `QLineEdit`（限定作用域） | 透明背景，无边框——全部视觉委托给父控件。 |
| `QLineEdit[maskC="42"]` | `lineedit-password-character: 42;` 渲染 `*` 而非平台圆点。 |
| `QPushButton`（限定作用域） | 透明背景，无边框；悬停时显示浅灰色背景。 |

获得焦点时的底部指示条由 `FluStyleSheetUtils::drawBottomLineIndicator` 在 `paintEvent` 中绘制。

## 注意事项

- 显示按钮仅在**鼠标按住时**切换回显模式（`MouseButtonPress` → 明文，`MouseButtonRelease` → 密文）。在按钮外松开不会改变状态。
- `FluPasswordBox` 继承 `FluWidget`，**不继承 `QLineEdit`**。内部的 `QLineEdit* m_edit` 是 `protected` 成员，没有公开获取文本的接口。如需在外部读取文本，需要子类化或新增公开访问方法。
- 控件具有 32px 固定高度。宽度灵活——通过 `setFixedWidth` 设置。
