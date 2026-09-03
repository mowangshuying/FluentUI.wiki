# Frameless Windows

> **Languages:** English | [简体中文](Topic-Frameless-Windows-zh-CN)

FluentUI ships two frameless-window backends (both **statically linked** from `3rdparty/`) plus a ready-made app shell.

## Option 1: FluFrameLessWidget (framelesshelper)

Based on [framelesshelper](https://github.com/wangwenx190/framelesshelper). Provides custom title bar, dragging, resizing, window shadow, snap/arrange and native behaviors.

```cpp
#include "controls/FluFrameLessWidget.h"

class MyWindow : public FluFrameLessWidget
{
  public:
    explicit MyWindow(QWidget* parent = nullptr) : FluFrameLessWidget(parent)
    {
        setWindowTitle("My App");
        resize(800, 600);
        // the built-in title bar is exposed as m_titleBar
        m_titleBar->setFixedHeight(36);
    }
};
```

Key members: `waitReady()` (block until the window is ready), `initialize()` (extension point), `updateStyleSheet()` slot (theme refresh). See [FluFrameLessWidget](FluFrameLessWidget) and the extended variant [FluFrameLessWidgetEx](FluFrameLessWidgetEx). The title bar is [FluFrameLessTitleBar](FluFrameLessTitleBar) (properties: `titleLabelAlignment`, min/max/close buttons, `extended`, `hideWhenClose`).

## Option 2: FluWindowKitWidget (qwindowkit)

Based on [qwindowkit](https://github.com/wangwenx190/qwindowkit), an alternative backend with a more native feel:

- [FluWindowKitWidget](FluWindowKitWidget) — widget-based base
- [FluWindowKitWindow](FluWindowKitWindow) — `QMainWindow`-based window
- [FluWindowKitTitleBar](FluWindowKitTitleBar) — title bar using [FluWindowkitButton](FluWindowkitButton) min/max/close controls

## Ready-made shell: FluMSWindow

`FluMSWindow` combines `FluFrameLessWidget` chrome with a `FluMSNavigationView` navigation shell — register pages with one call:

```cpp
window->addWidget(FluAwesomeType::Home, tr("Home"), "home", new HomePage, FluMSNavigationItemPosition::Normal);
```

See [FluMSWindow](FluMSWindow) and the runnable demo `examples/FluMSWindowDemo.cpp` / `examples/FluFrameLessDemo.cpp`.
