# 项目结构

> **语言：** [English](Guide-02-Project-Structure) | 简体中文

```
FluentUI/
├── controls/      # 187 个 Fluent 控件 — 静态库 `FluentUI::Controls`
├── utils/         # 主题 / 图标 / 配置工具 — 静态库 `FluentUI::Utils`
├── gallery/       # 主演示应用 — 可执行文件，59 个控件展示页
├── examples/      # 单控件演示 — 可执行文件，76 个 Demo
├── bindings/      # PySide6 绑定（Shiboken6 生成）
├── 3rdparty/      # 源码集成的第三方库（framelesshelper、qwindowkit — 静态链接，无独立 DLL）
├── stylesheet/    # QSS 文件：light / dark / atomOneDark — 每主题 195 份（共 585）
├── code/          # Gallery 代码面板展示的 Markdown 示例（61 个）
├── i18n/          # 翻译 — Controls 与 Gallery 的 en-US / zh-CN .ts/.qm
├── scripts/       # 构建 / 打包 / 清理 / 格式化 / 翻译 / 打标签脚本
├── res/           # 资源与图片（ControlImages、Segoe_Fluent_Icons.ttf 等）
├── config/        # 运行时配置（config.ini，默认主题 AtomOneDark）
├── docs/          # 项目文档与截图
└── build/         # CMake 构建树（gitignore）
```

## 库目标

- `FluentUI::Controls` — 全部 187 个 `Flu*` 控件
- `FluentUI::Utils` — `FluThemeUtils`、`FluStyleSheetUtils`、图标工具

## 示例

`examples/` 下的每个 `FluXxxDemo` 都与一个 `.h`/`.cpp` 配对的 Gallery 展示页对应；`examples/main.cpp` 当前实例化单个示例（如 `FluProgressBarDemo`）。