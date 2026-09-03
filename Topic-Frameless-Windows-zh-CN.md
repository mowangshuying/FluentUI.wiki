# 无边框窗口

> **语言：** [English](Topic-Frameless-Windows) | 简体中文

FluentUI 提供两套无边框窗口后端（均由 `3rdparty/` **静态链接**）以及一个成品应用外壳。

## 方案一：FluFrameLessWidget（framelesshelper）

基于 [framelesshelper](https://github.com/wangwenx190/framelesshelper)，提供自定义标题栏、拖拽、缩放、窗口阴影、贴边/排列与原生行为。

```cpp
#include "controls/FluFrameLessWidget.h"

class MyWindow : public FluFrameLessWidget
{
  public:
    explicit MyWindow(QWidget* parent = nullptr) : FluFrameLessWidget(parent)
    {
        setWindowTitle("My App");
        resize(800, 600);
        // 内置标题栏通过 m_titleBar 访问
        m_titleBar->setFixedHeight(36);
    }
};
```

关键成员：`waitReady()`（阻塞直到窗口就绪）、`initialize()`（扩展点）、`updateStyleSheet()` 槽（主题刷新）。参见 [FluFrameLessWidget](FluFrameLessWidget-zh-CN) 及扩展变体 [FluFrameLessWidgetEx](FluFrameLessWidgetEx-zh-CN)。标题栏为 [FluFrameLessTitleBar](FluFrameLessTitleBar-zh-CN)（属性：`titleLabelAlignment`、最小化/最大化/关闭按钮、`extended`、`hideWhenClose`）。

## 方案二：FluWindowKitWidget（qwindowkit）

基于 [qwindowkit](https://github.com/wangwenx190/qwindowkit)，体感更接近原生的替代后端：

- [FluWindowKitWidget](FluWindowKitWidget-zh-CN) —— 部件基类
- [FluWindowKitWindow](FluWindowKitWindow-zh-CN) —— 基于 `QMainWindow` 的窗口
- [FluWindowKitTitleBar](FluWindowKitTitleBar-zh-CN) —— 使用 [FluWindowkitButton](FluWindowkitButton-zh-CN) 最小化/最大化/关闭按钮的标题栏

## 成品外壳：FluMSWindow

`FluMSWindow` 将 `FluFrameLessWidget` 外观与 `FluMSNavigationView` 导航外壳组合，一行调用注册页面：

```cpp
window->addWidget(FluAwesomeType::Home, tr("Home"), "home", new HomePage, FluMSNavigationItemPosition::Normal);
```

参见 [FluMSWindow](FluMSWindow-zh-CN) 与可运行示例 `examples/FluMSWindowDemo.cpp` / `examples/FluFrameLessDemo.cpp`。
