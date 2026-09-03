# 参与贡献

> **语言：** [English](Guide-07-Contributing) | 简体中文

## 代码风格

- `.clang-format` 基于 Google 风格。
- 缩进：**4 空格**；列宽限制：**249**。
- 所有控件以 `Flu` 前缀命名（`FluPushButton`）。
- 头文件/源文件配对：`FluXxx.h` / `FluXxx.cpp`。
- 可通过 `scripts/format.bat`（或 `format.sh`）执行格式化。

## 提交规范

使用 [Conventional Commits](https://www.conventionalcommits.org/)：

```
<type>(<scope>): <subject>
```

- `type` 必须为以下之一：`feat`、`docs`、`fix`、`refactor`、`chore`、`perf`、`style`、`test`。
- `scope`、`subject` 及提交正文使用**英文**（提交信息中不允许中文）。
- 一次提交只做一件事，不混入无关变更。

示例：

```
feat(FluToolTip): add ToolTip control with 8 placements and gallery page
fix(FluProgressBar): align with the WinUI3 spec and fix state fade transitions
docs(gallery): add code samples for the ProgressBar and InfoBadge example boxes
```

## 新增一个控件

1. 在 `controls/` 创建 `FluXxx.h` / `FluXxx.cpp`，从合适的 Qt/Fluent 基类派生。
2. 添加三套主题的 QSS `stylesheet/<theme>/FluXxx.qss`，并在 `controls/CMakeLists.txt` 与 `controls/ControlsQss.qrc` 登记。
3. 遵循主题模式：构造函数调用 `onThemeChanged()` 并连接 `FluThemeUtils::themeChanged`。
4. 在 `gallery/` 添加 Gallery 页面 `FluXxxPage`（含 DisplayBox 演示与 `code/FluXxxPageCode1.md` 示例），并在 `gallery/FluGalleryWindow.cpp`、`gallery/CMakeLists.txt` 及 Gallery 的 `.qrc` 文件登记。
5. 可选：添加单控件示例 `examples/FluXxxDemo`。

## 与 WinUI 3 对齐

（重新）实现控件时，优先匹配官方 `microsoft-ui-xaml` 规范（尺寸、圆角、主题色、动画时长）。参考值见 [CHN-05 主题与 QSS](Guide-05-Theming-zh-CN)。

## 测试

- Gallery 与 `examples/` 的 Demo 是主要的手工验证面。
- 控件编译进 `FluentUI::Controls` 静态库；运行 `cmake --build` 验证编译。
- Python 绑定变更还需重新生成 Shiboken 类型并运行 `bindings/PySide6/test_bindings.py`。