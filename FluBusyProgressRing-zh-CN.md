# FluBusyProgressRing

> **语言：** [English](FluBusyProgressRing) | 简体中文

*分类：覆盖与反馈 · [控件清单](Guide-04-Controls-zh-CN)*

## 概述

持续旋转的不确定态忙碌圆环，`circleColor` 属性设置圆环颜色。

继承：`FluBusyProgressRing` → `FluWidget`。

## 用法

```cpp
#include "controls/FluBusyProgressRing.h"

auto* w = new FluBusyProgressRing(this);
```

## API
### 构造函数
| 签名 | 说明 |
|---|---|
| `FluBusyProgressRing(QWidget* parent = nullptr)` | 构造函数。 |

### 属性（Q_PROPERTY）
| 属性 | 类型 | 读取 | 写入 | 通知信号 |
|---|---|---|---|---|
| `circleColor` | `QColor` | `getCircleColor` | `setCircleColor` | `` |

### 公有槽
| 槽 |
|---|
| `void onThemeChanged()` |

### 公有方法
| 方法 |
|---|
| `QColor getCircleColor()` |
| `void setCircleColor(QColor color)` |
| `QPointF getPoint(int angle)` |
| `int getSpeed(int angle)` |

## 样式

`FluBusyProgressRing` 在构造与主题切换时自动加载 `FluBusyProgressRing.qss`，样式文件位于 `stylesheet/{light,dark,atomOneDark}/FluBusyProgressRing.qss`。主题切换由 `FluThemeUtils::setTheme()` → `themeChanged` 驱动。

## 另见

- [控件清单](Guide-04-Controls-zh-CN)
- [FluDialog](FluDialog-zh-CN)
- [FluMessageBox](FluMessageBox-zh-CN)
- [FluInfoBar](FluInfoBar-zh-CN)
- [FluInfoBarMgr](FluInfoBarMgr-zh-CN)
- [FluTeachingTip](FluTeachingTip-zh-CN)
