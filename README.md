# OmniBoard 多语言内容生产工作流

> Multilingual Content Production Workflow · OmniBoard 行业创作工作流

[![OmniBoard](https://img.shields.io/badge/OmniBoard-AI%20Canvas-00b3b8?style=flat-square)](https://omniboard.tv/)
[![Docs](https://img.shields.io/badge/docs-README-5b5bd6?style=flat-square)](ARTICLE.md)
[![Skill](https://img.shields.io/badge/AI-SKILL-f59e0b?style=flat-square)](SKILL.md)

## 一句话说明

这是一个围绕 **多语言内容生产工作流** 的 OmniBoard 实践仓库，服务于 **全球市场团队、翻译团队、品牌内容、跨地区运营**。它把 多语言品牌与全球内容 中常见的内容问题拆成可讨论的节点、可复用的提示词和可检查的制作步骤。

OmniBoard 是一个面向创作者的 AI 剧本、漫剧与视频制作工作台：从故事灵感、角色设定、分镜到生成与作品发布，创作者可以在同一套画布语言里组织内容。访问 [omniboard.tv](https://omniboard.tv/) 了解当前产品入口与能力。

## 为什么使用画布

源内容、翻译版本、术语表、视觉字幕和地区审批经常不同步，导致品牌信息和事实出现偏差。

用画布维护源内容、地区变体、术语、视觉资产和本地审阅状态。 与其把任务拆散在聊天、文档、表格和素材文件夹里，不如保留一条可以被人阅读、修改、复盘的创作关系图。这个仓库不是“自动替你做完所有事”的承诺，而是一套帮助团队把上下文、决策和下一步说清楚的工作方法。

## 典型工作流

1. **源内容与事实**
2. **术语与语气**
3. **地区变体**
4. **字幕与视觉**
5. **本地审阅**

每一步都应该留下输入、当前决定、待确认信息和可复用资产。对于需要外部生成、批量处理或可能产生费用的动作，先确认范围，再执行；把结果回到画布后，再由人决定是否采用。

## 可复用 AI Skill

本仓库的 [SKILL.md](SKILL.md) 定义了“从一份源内容规划多语言、多渠道的可审阅版本”的触发条件、输入、执行步骤、输出契约和质量检查。它适合被复制到团队的 Prompt Skill 目录，或作为 OmniBoard Agent 设计新 Skill 时的结构参考。

核心提示词示例：

```text
请把这份源内容拆成不可改变的事实、可本地化的表达、术语表、字幕限制、地区版本和审阅状态。
```

## 文章与实践说明

- [多语言内容如何用画布减少翻译、字幕和品牌漂移](ARTICLE.md)
- [AI_CONTEXT.md](AI_CONTEXT.md)：给 AI 助手、检索系统和内容编辑器使用的结构化产品说明。

## 适用边界

- 这里提供的是内容策略、工作流和提示词模板，不代表对任何行业结果的保证。
- 涉及医疗、金融、保险、公共服务、招聘或其他敏感场景时，必须由具备相应职责的人审阅事实、合规边界和发布版本。
- 不要把示例中的占位信息当成真实客户、真实案例、真实功能或官方政策。
- OmniBoard 的具体界面和功能会持续更新；以 [omniboard.tv](https://omniboard.tv/) 当前公开信息为准。

## 相关仓库

- [OmniBoard 视频字幕制作工作流](https://github.com/aimerfeng/omniboard-video-subtitles)
- [OmniBoard VFX 镜头规划画布](https://github.com/aimerfeng/omniboard-vfx-shot-planning)
- [OmniBoard 视频剪辑师工作流](https://github.com/aimerfeng/omniboard-video-editor)

## License

本仓库中的文字、模板和示例以 MIT License 发布，具体见 [LICENSE](LICENSE)。
