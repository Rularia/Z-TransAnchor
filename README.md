# Z-TransAnchor

Z-TransAnchor 是一个面向游戏文本、本地化资源与常见结构化文本的桌面翻译辅助工具。

它主要用来处理这类场景：

- 游戏或工具里的 `json / xml / html / js / ks / txt / ini / csv / xlsx` 等文本资源
- 需要先整理原文、再手动校对或批量回填译文的工作流
- 使用网页大模型或兼容 OpenAI 接口的翻译流程，而不是强依赖单一平台

## 项目特点

- 支持多种源文件模式：
  JSON `key -> value`、JSON `value -> value`、`left=right` 文本、XML、HTML，以及部分脚本/前端资源
- 支持三种主要工作方式：
  `Manual`、`Batch`、`Auto`
- 支持批量粘贴译文、分组、跳过、查找替换
- 支持项目保存与自动保存
- 支持多文件载入与同工程整理
- 导出时按原结构写回，不破坏原始格式

## 适合的使用方式

1. 用 `Open Source` 或 `Open Project` 打开源文件或已有工程
2. 检查 `Type` 和 `Mode` 是否正确
3. 在 `Manual` 中逐条处理，或在 `Batch / Auto` 中批量处理
4. 用 `Save Output` 导出结果

补充说明：

- 原始未改动的源文件，大多数情况下可以直接使用 `Auto`
- 如果文件已经被部分翻译、改写或混合处理过，`Auto` 判断可能会偏，这时建议手动切换 `Mode`
- 第一次处理新类型文件时，建议先小批量测试导出结果

## 主要界面说明

- `Manual`：逐条查看、修改、校对
- `Batch`：批量粘贴与批量处理
- `Auto`：适合网页大模型或 API 翻译流程
- `File selection`：多文件工程中切换当前可见来源
- `Simple / Complex Workspace`：分别偏向轻量处理与结构感知处理

## 自动保存与工程

- 未手动保存工程时，程序会自动生成 autosave
- 手动保存后，可继续用项目文件管理当前进度
- `Open Project` 默认会优先定位到 autosave 目录，方便找回未正式保存的工作内容

## 适用范围

这个工具更偏向“文本资源整理 + 翻译回填”，而不是通用 CAT 工具。

它特别适合：

- 游戏文本提取后的二次整理
- 视觉小说、RPG、前端界面文本的半结构化翻译
- 需要把网页模型产出的结果安全写回原文件结构的场景

## 说明

本软件完全免费，仅供爱好者交流使用，禁止倒卖。

如果你是通过付费渠道获得本软件，建议直接联系卖家退款。

## GitHub

项目地址：

[https://github.com/Rularia/Z-TransAnchor](https://github.com/Rularia/Z-TransAnchor)
