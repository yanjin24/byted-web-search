# byted-web-search 增强版

为 AI Agent 提供豆包联网搜索能力。在同一个 Skill 中，Agent 可以**检索全球多语种网页、按关键词找图、用参考图查找相似图片**，也可以按发布时间和来源权威性筛选网页。

本项目基于火山引擎官方 `byted-web-search` Skill 1.3.8，保留了 Custom 搜索能力，并精简了 Agent 需要加载的指令。新增的 Global 搜索覆盖多语种技术博客和开发者社区。在本项目的对比测试中，Global 在这类技术查询上的搜索结果质量优于 Custom，因此本版在使用 API Key 时默认启用 Global。

## 与官方版的区别

| 能力 | 官方 Skill 1.3.8 | 本版 |
| --- | --- | --- |
| 网页搜索 | 仅支持 Custom | 新增并默认启用 Global 全球多语种搜索（使用 API Key 时），保留 Custom 的时间和来源筛选 |
| 文搜图 | 仅支持 Custom | 支持 Global 和 Custom，Global 结果同时提供图片直链和来源网页 |
| 以图搜图 | 不支持 | 可用本地图片或网络图片查找相似图，也可补充关键词缩小范围 |
| 长文本搜索 | 脚本会拦截过长的搜索词 | 可直接提交完整问题或原文片段，实际检索长度由服务端决定 |
| Agent 上下文 | 包含大量触发词和重复的调用规则 | 精简技能描述和指令，减少上下文占用 |
| 终端兼容性 | 部分中文终端遇到特殊字符时可能中断 | 支持在 GBK 等非 UTF-8 环境中输出多语种搜索结果 |
| Agent Plan 配置 | 凭证异常时可能无法显示配置入口 | 可从错误提示直接找到 API Key 管理入口 |

## 安装与配置

将 [byted-web-search/](byted-web-search/) 整个目录放入 Agent 的 `skills` 目录，按[配置指南](byted-web-search/references/setup-guide.md)设置凭证。完整参数见 [SKILL.md](byted-web-search/SKILL.md)。
