# 更新日志

> **语言：** [English](Changelog) | 简体中文

发布说明维护在主仓库 [`docs/`](https://github.com/mowangshuying/FluentUI/tree/master/docs) 目录。

## v1.0.8（2026-08-02）

要点（完整说明：[`docs/release-notes-1.0.8.md`](https://github.com/mowangshuying/FluentUI/blob/master/docs/release-notes-1.0.8.md)，2025-10 起共 289 次提交）：

- **PySide6 Python 绑定（全新）** —— 基于 Shiboken6，支持 wheel 打包（`PySide6FluentUI`），覆盖按钮、输入、导航、容器、对话框、窗口控件与工具类；新增 `FluStackedLayoutWrap` 绕过 Shiboken 的 QLayout 限制。
- **FluHNavigation 重构** —— Gallery 横向导航带切换动画、分组子项 flyout、自绘 `FluHNavigationIndicator` 指示器，导航状态跨会话持久化，修复 10+ 项问题。
- **WinUI3 风格垂直导航** —— 条目布局、图标渲染、指示器高度动画与圆角优化。
- **主题切换性能优化** —— `themeChanged` 延迟至 `QTimer::singleShot`，批量 QSS 更新 + 缓存；点击响应从约 13 秒降至 <1 毫秒。
- **工程结构重构** —— 顶层目录统一小写、脚本集中到 `scripts/`、全部第三方库静态链接、移除 IconTool。
