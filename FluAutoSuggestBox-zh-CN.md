# FluAutoSuggestBox（自动建议框）

> **语言：** [English](FluAutoSuggestBox) | 简体中文

## 概述

`FluAutoSuggestBox` 是带有输入建议功能的文本控件，继承自 `FluWidget`，由一个 `QLineEdit` 和一个 `FluCompleterMenu`（圆角弹出菜单）组合而成。右侧可选地显示一个搜索图标按钮。

候选词存储在内部的 `std::vector<QString>` 中，按前缀（大小写敏感）匹配用户输入，排序后在输入框下方弹出显示。

## 用法

### 基本自动建议

```cpp
#include "controls/FluAutoSuggestBox.h"

auto box = new FluAutoSuggestBox(this);
box->setFixedWidth(300);
box->setKeys({ tr("a"), tr("ab"), tr("abc"), tr("abcd"), tr("abcde") });
```

### 搜索模式（带搜索按钮）

构造时第一个参数传 `true` 即可显示搜索图标按钮，点击时发射 `searchButtonClicked` 信号：

```cpp
auto searchBox = new FluAutoSuggestBox(true, this);
searchBox->setFixedWidth(300);
searchBox->setPlaceholderText(tr("搜索..."));
searchBox->setKeys({ tr("apple"), tr("banana"), tr("cherry"), tr("date") });

connect(searchBox, &FluAutoSuggestBox::searchButtonClicked, this, [=]() {
    qDebug() << "搜索:" << searchBox->getText();
});
```

### 监听建议选择

```cpp
connect(box, &FluAutoSuggestBox::currentTextChanged, [](const QString& text) {
    qDebug() << "选中:" << text;
});
connect(box, &FluAutoSuggestBox::currentIndexChanged, [](int idx) {
    qDebug() << "索引:" << idx;
});
```

### 动态更新候选词

```cpp
box->addKey(tr("新候选"));
box->addKeys({ tr("甲"), tr("乙") });
box->clearKeys();
```

### 运行时开关搜索按钮

```cpp
box->setSearch(true);   // 显示搜索图标按钮
box->setSearch(false);  // 隐藏（默认）
```

## API

### 构造函数

| 方法 | 说明 |
|------|------|
| `FluAutoSuggestBox(bool isSearch = false, QWidget* parent = nullptr)` | `isSearch` 为 `true` 时显示搜索图标按钮。 |

### 公开方法

| 方法 | 说明 |
|------|------|
| `setKeys(std::vector<QString> keys)` | 替换全部候选词（先清空再添加）。 |
| `setKey(QString key)` | 替换全部候选词为单个键。 |
| `addKeys(std::vector<QString> keys)` | 追加多个候选词（自动去重并排序）。 |
| `addKey(QString key)` | 追加单个候选词（重复则忽略）。 |
| `clearKeys()` | 清空全部候选词。 |
| `getText()` / `setText(QString)` | 获取或设置输入框文本。 |
| `setPlaceholderText(QString)` / `getPlaceholderText()` | 空状态提示文本。 |
| `setSearch(bool)` / `getSearch()` | 显示或隐藏搜索图标按钮。 |
| `setEnabled(bool)` | 启用/禁用输入框和搜索按钮。 |

### 信号

| 信号 | 说明 |
|------|------|
| `searchButtonClicked()` | 点击搜索图标按钮时发射。 |
| `currentTextChanged(QString text)` | 从弹出菜单中选中建议时发射。 |
| `currentIndexChanged(int index)` | 选中建议的零基索引。 |

### 动态属性

| 属性 | 类型 | 值 |
|------|------|----|
| `isFocused` | `bool` | 内部线编辑框有焦点时为 `true`，用于 QSS 切换焦点边框样式。 |

## 样式 / QSS

`FluAutoSuggestBox.qss` 定义了以下选择器：

| 选择器 | 视觉效果 |
|--------|----------|
| `FluAutoSuggestBox` | 4px 圆角，1px 边框（底边更深），主题色背景，`padding: 2px`。 |
| `FluAutoSuggestBox:hover` | 微调背景色。 |
| `FluAutoSuggestBox[isFocused=true]` | 2px 强调色底边框。 |
| `QLineEdit`（限定作用域） | 透明背景，无边框。 |
| `QPushButton`（限定作用域） | 透明背景；悬停时显示浅灰色 4px 圆角背景。 |

弹出建议菜单使用 `FluCompleterMenu` 的样式，遵循圆角菜单 QSS 规范。详见 `FluCompleterMenu`。

## 注意事项

- 匹配方式为**仅前缀、大小写敏感**（`key.indexOf(text) == 0`）。输入 "Ab" 不会匹配 "abc"。
- 每次插入后候选词按字母序排序，重复项自动丢弃。
- 弹出菜单最多显示 5 项（`setMaxVisibleItems(5)`），超出部分可滚动。
- `FluAutoSuggestBox` 继承 `FluWidget`，不继承 `QLineEdit`。如需直接访问内部线编辑框，需要子类化。
