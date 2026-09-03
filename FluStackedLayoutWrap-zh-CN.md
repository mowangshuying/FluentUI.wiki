# FluStackedLayoutWrap

> **语言：** [English](FluStackedLayoutWrap) | 简体中文

*分类：导航 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

包装 `FluStackedLayout` 的辅助 `QObject`，便于在控件组合中持有布局与宿主部件。

继承：`FluStackedLayoutWrap` → `QObject`。

## 用法

```cpp
#include "controls/FluStackedLayoutWrap.h"

auto* w = new FluStackedLayoutWrap(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `explicit FluStackedLayoutWrap(QWidget* parent = nullptr)` | 构造函数。 |

### 公有方法
| 方法 |
|---|
| `void addWidget(const QString& str, QWidget* w)` |
| `int addWidget(QWidget* w)` |
| `void removeWidget(const QString& str, QWidget* w)` |
| `void setCurrentWidget(const QString& str)` |
| `QWidget* getWidget(const QString& str)` |
| `FluStackedLayout* layout() const` |

## 样式

`FluStackedLayoutWrap` 无专属 QSS 文件，样式继承自基类/父容器，或在 `paintEvent` 中自绘。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluHNavigationView](FluHNavigationView-zh-CN)
- [FluVNavigationView](FluVNavigationView-zh-CN)
- [FluMSNavigationView](FluMSNavigationView-zh-CN)
- [FluMenuBar](FluMenuBar-zh-CN)
- [FluPMenuBar](FluPMenuBar-zh-CN)
