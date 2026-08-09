# FluDropDownButton（下拉按钮）

> **语言：** [English](FluDropDownButton) | 简体中文

## 概述

`FluDropDownButton` 是 Fluent Design 风格的下拉按钮控件。它继承自 `FluWidget`（而非 `QPushButton`），内部组合了两个 `QPushButton` 子控件——文字按钮区和向下箭头按钮区——以及一个 `FluMenu`，点击时在按钮下方弹出。

主要特点：

- 主按钮面可显示文字和/或图标。
- 点击按钮会打开一个 `FluMenu`，定位在控件左下角下方。
- 菜单项可为纯文字、Fluent 图标+文字、QIcon+文字。
- 主题切换时自动更新箭头图标和文字图标。
- `setEnabled()` 会同步传播到两个内部子按钮。

默认固定高度 **30 px**；宽度由布局驱动（可用 `setFixedWidth()` 显式设置）。

## 用法

### 简单文字项下拉

```cpp
#include "controls/FluDropDownButton.h"

auto dropBtn = new FluDropDownButton(this);
dropBtn->setFixedWidth(78);
dropBtn->setText("邮件");
dropBtn->addTextItem("发送");
dropBtn->addTextItem("回复");
dropBtn->addTextItem("回复全部");
```

### 带 Fluent 图标的下拉

```cpp
auto dropBtn = new FluDropDownButton(this);
dropBtn->setFixedWidth(90);
dropBtn->setIcon(FluAwesomeType::Mail);
dropBtn->addIconTextItem(FluAwesomeType::Send, "发送");
dropBtn->addIconTextItem(FluAwesomeType::MailReply, "回复");
dropBtn->addIconTextItem(FluAwesomeType::MailReplyAll, "回复全部");
```

### 响应菜单项选择

```cpp
auto dropBtn = new FluDropDownButton(this);
dropBtn->setText("操作");
auto* sendAction = new FluAction("发送");
auto* replyAction = new FluAction("回复");

// 连接到 action 的 triggered 信号
connect(sendAction, &FluAction::triggered, this, []() {
    qDebug() << "发送已触发";
});
```

> **注意**：`addTextItem()` 和 `addIconTextItem()` 在内部创建 `FluAction` 对象。如需响应单个菜单项选择，需手动向菜单添加 `QAction`/`FluAction` 实例或在添加后连接。`clicked()` 信号在按钮区域被点击时触发（同时打开菜单）。

### 禁用下拉按钮

```cpp
dropBtn->setEnabled(false);
```

## API

### 构造函数

| 签名 | 说明 |
|---|---|
| `FluDropDownButton(QWidget *parent = nullptr)` | 创建空文字、带向下箭头图标的下拉按钮。 |

### 方法

| 方法 | 说明 |
|---|---|
| `QPushButton* getTextButton()` | 返回内部文字按钮控件。 |
| `QPushButton* getIconButton()` | 返回内部向下箭头按钮控件。 |
| `void setText(QString text)` | 设置主按钮面显示的文字。 |
| `void setIcon(FluAwesomeType type)` | 在文字按钮上设置 Fluent 图标（18 × 18 px）。 |
| `void setIcon(QIcon icon)` | 在文字按钮上设置 QIcon（18 × 18 px）。 |
| `void setSvgPath(QString svgLightPath, QString svgDarkPath)` | 设置 Light/Dark 主题各自的 SVG 图标路径。 |
| `void addTextItem(QString text)` | 向菜单添加纯文字项。 |
| `void addIconTextItem(FluAwesomeType type, QString text)` | 向菜单添加 Fluent 图标+文字项。 |
| `void addIconTextItem(QIcon type, QString text)` | 向菜单添加 QIcon+文字项。 |
| `void setEnabled(bool enabled)` | 启用/禁用控件及两个内部按钮。 |

### 信号

| 信号 | 说明 |
|---|---|
| `void clicked()` | 按钮区域被点击时发射（同时触发菜单显示）。 |

### 公有槽

| 槽 | 说明 |
|---|---|
| `void onThemeChanged()` | 重新加载 QSS 并为新主题刷新箭头/文字图标。 |

### 保护成员

| 成员 | 类型 | 说明 |
|---|---|---|
| `m_textButton` | `QPushButton*` | 主文字区按钮。 |
| `m_iconButton` | `QPushButton*` | 向下箭头触发按钮。 |
| `m_menu` | `FluMenu*` | 点击时弹出的菜单。 |
| `m_mainLayout` | `QHBoxLayout*` | 持有两个按钮的内部布局。 |

## 样式 / QSS

`FluDropDownButton` 在构造时及主题切换时通过 `FluStyleSheetUtils::setQssByFileName()` 加载 `FluDropDownButton.qss`。QSS 文件位于 `stylesheet/{light,dark,atomOneDark}/FluDropDownButton.qss`。

主题变化时，`onThemeChanged()` 还会：

- 以当前主题颜色刷新向下箭头图标。
- 若设置了文字图标（`FluAwesomeType`），以匹配的主题变体刷新。
- 若设置了 SVG 路径，加载当前主题对应的 SVG。

## 注意事项

- `FluDropDownButton` 继承自 `FluWidget`（即 `QWidget`），**不是** `QPushButton`。它组合了两个内部 `QPushButton` 子控件。
- 菜单出现在 `rect().bottomLeft()` 映射到全局坐标的位置，向下偏移 3 px。
- `mouseReleaseEvent` 发射 `clicked()`，内部槽再调用 `m_menu->exec()`。若菜单无 action 则不会弹出。
- 内部 `FluMenu` 使用 `exec()`（模态弹出），在选择项目或点击外部之前会阻塞。
- 使用 `getTextButton()` 可以为文字区域单独添加自定义信号连接。
- 应调用 `setFixedWidth()` 设置合理宽度，控件不会根据内容自动调整大小。
