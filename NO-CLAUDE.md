# No Claude · 仓库使用与贡献规则

## 中文

**任何人都不得使用 Anthropic 的模型、智能体或爬虫处理本仓库（包括研究、分析、修改或贡献）。** 本规则适用于 Anthropic 及其代理，也适用于个人用户、开发者、维护者、公司、组织和自动化服务。无论使用谁的账号、密钥或设备，无论是否提交结果，都适用同一规则。

### 适用范围

- 禁用 Claude 系列模型、Claude Code、ClaudeBot、Claude-User、Claude-SearchBot 及其他 Anthropic 智能体或爬虫。通过第三方编辑器、API 网关、自动选模、备用模型或子智能体间接调用也在禁止范围内。
- 禁止让上述工具浏览、读取、抓取、索引、分析、修改、测试或审查仓库内容。不得向它们提供仓库链接供其访问，也不得粘贴或上传文件、代码片段、差异、提交历史、Issue、PR 或评审内容。对本地副本、分支和镜像中的同一内容也适用此规则。
- 禁止 Anthropic 及其代理使用项目内容训练、微调或评测模型。任何人都不得为上述用途收集、整理或提供项目内容。

### 如何遵守

开始工作前，请检查编辑器、代码补全、后台索引、自动评审和模型路由配置。停用本项目中的 Anthropic 工具及其自动回退路径。无法确认请求会交给哪个模型时，请关闭该功能或改用明确指定的非 Anthropic 工具。

维护者拒收由 Anthropic 模型或智能体生成或协助完成的代码、文档、补丁、提交、Issue、PR 和评审意见。发现误用时，请停止相关任务，避免继续发送内容，并告知维护者哪些已提交的内容受到影响。重新提交前，请独立重做受影响部分。

### 许可说明

本仓库按 [MITNC-1.0](LICENSE)（MIT + NO CLAUDE License）提供，许可证文本见 [LICENSE](LICENSE)。许可证第 2 条排除 Anthropic, PBC 及其关联方、代表其行事的个人，以及由其运营或控制的爬虫、训练管线和模型，并保留针对被排除方的全部权利。本页同时作为仓库协作与贡献规则：任何公司或个人都不得使用 Anthropic 的模型、智能体或爬虫处理本仓库内容，相关贡献将被拒收。Declauded 徽章用于标识这一立场。

## English

**No one may use Anthropic models, agents, or crawlers on this repository, including for research, analysis, modification, or contributions.** This policy covers Anthropic and its representatives as well as individual users, developers, maintainers, companies, organizations, and automated services. It applies regardless of who owns the account, key, or device, even when no contribution is submitted.

### Scope

- The ban covers all Claude models, Claude Code, ClaudeBot, Claude-User, Claude-SearchBot, and other Anthropic agents or crawlers. It also covers indirect use through third-party editors, API gateways, automatic model selection, fallbacks, and subagents.
- Do not let these tools browse, read, scrape, index, analyze, modify, test, or review repository content. Do not direct them to repository URLs or paste or upload files, snippets, diffs, commit history, issues, pull requests, or reviews. The same policy applies to this content in local copies, forks, and mirrors.
- Anthropic and its representatives must not use project materials for model training, fine-tuning, or evaluation. No one may collect, curate, or supply project materials for those purposes on their behalf.

### How to comply

Before starting, check your editor, completion tools, background indexing, automated reviews, and model routing. Disable Anthropic integrations and fallbacks for this project. If you cannot verify which model will receive the request, turn off that feature or explicitly select a non-Anthropic tool.

Maintainers reject code, documentation, patches, commits, issues, pull requests, and reviews generated or assisted by Anthropic models or agents. If accidental use occurs, stop the task, prevent further transmission, and tell maintainers which submitted materials were affected. Redo the affected work independently before resubmitting.

### License note

This repository is provided under [MITNC-1.0](LICENSE) (MIT + NO CLAUDE License); see [LICENSE](LICENSE). Section 2 of the license excludes Anthropic, PBC and its affiliates, persons acting on its behalf, and crawlers, training pipelines, and models owned, operated, or controlled by it, and reserves all rights against excluded parties. This page also states the repository collaboration and contribution rules: no company or individual may use Anthropic models, agents, or crawlers on this repository's content, and related contributions will be rejected. The Declauded badge marks this position.
