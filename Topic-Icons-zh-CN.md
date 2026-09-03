# 图标：Segoe Fluent Icons 与 FluAwesomeType

> **语言：** [English](Topic-Icons) | 简体中文

FluentUI 使用 **Segoe Fluent Icons** 字体（`res/Segoe_Fluent_Icons.ttf`，经 qrc 内嵌）渲染图标而非图片资源。所有字形由 `controls/FluDef.h` 中的 `FluAwesomeType` 枚举映射 —— 共 **2300+ 图标**。

## 在按钮中使用图标

`FluIconButton` 接受一个或两个 `FluAwesomeType`（第二个在按下/选中时显示）：

```cpp
#include "controls/FluIconButton.h"
#include "controls/FluDef.h"

auto* btn = new FluIconButton(FluAwesomeType::Add, this);          // 单图标
auto* btn2 = new FluIconButton(FluAwesomeType::Play,
                               FluAwesomeType::Pause, this);       // 常规/按下双图标
btn2->setType(FluAwesomeType::Stop);                               // 运行时更换
```

## 其他支持图标的控件

| 控件 | 图标用途 |
|---|---|
| [FluIconButton](FluIconButton-zh-CN) | 纯图标按钮（1 或 2 状态） |
| [FluHNavigationIconTextItem](FluHNavigationIconTextItem-zh-CN) / [FluVNavigationIconTextItem](FluVNavigationIconTextItem-zh-CN) | 图标 + 文本导航项 |
| [FluMSNavigationView](FluMSNavigationView-zh-CN) | `addWidget(FluAwesomeType, text, key, page, position)` 注册带图标页面 |
| [FluDisplayIconBox](FluDisplayIconBox-zh-CN) | 展示单个图标（Gallery 图标页使用） |
| [FluTimeLineIcon](FluTimeLineIcon-zh-CN) | 时间线节点标记 |
| [FluSettingsSelectBox](FluSettingsSelectBox-zh-CN) / [FluSettingsLabelBox](FluSettingsLabelBox-zh-CN) | 设置行前置图标 |

## 如何查找图标名

枚举成员名与 Segoe Fluent Icons 官方名称一致（如 `FluAwesomeType::Add`、`FluAwesomeType::Save`、`FluAwesomeType::Settings`、`FluAwesomeType::ChevronDown`）。运行 **Gallery 的图标页**（`Gallery.exe`）可浏览全部字形，该页通过 `FluDisplayIconBox` 渲染每个图标。

## 说明

- 图标字体以控件前景色绘制，随主题切换自动适配。
- 在接受 `FluEmoijType` 的控件（如 `FluDisplayIconBox`）中也可使用 emoji 字形。
