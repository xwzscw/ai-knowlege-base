# AGENTS.md

## 项目概述
AI 知识库助手——自动从 GitHub Trending 和 Hacker News 采集 AI/LLM/Agent 领域最新技术动态，经由大模型分析后结构化为 JSON 条目，支持多轮整理沉淀为高质量知识文章，并通过 Telegram 和飞书等多渠道分发。

## 技术栈

- 语言: Python 3.12
- AI 编排: OpenCode + 国产大模型（DeepSeek/Qwen/GLM/Kimi）
- 工作流: LangGraph（第 3 周引入）
- 部署: OpenClaw（第 4 周引入）
- 依赖管理: pip + requirements.txt
- 版本控制: Git

## 编码规范

- 遵循 **PEP 8** 风格，`snake_case` 命名
- 所有公开函数和类必须包含 **Google 风格 docstring**
- **禁止裸 `print()`**——使用 `logging` 模块输出（`logging.info/debug/warning/error`）
- 类型注解强制标注（函数签名需包含参数/返回值类型）
- 配置集中管理，禁止硬编码敏感信息（token、secret 统一从 `.env` 或 `config.py` 读取）
- 禁止 import *
- 文件编码统一 UTF-8

## 项目结构

```
.
├── knowledge/
│   ├── raw/              # 原始采集条目（JSON）
│   └── articles/         # 整理后的知识文章（Markdown）
├── .opencode/
│   ├── agents/           # Agent 角色定义与配置
│   └── skills/           # 自定义技能（采集/分析/format 等）
├── AGENTS.md             # 本文件（Agent 操作指南）
└── AGENTCYCLE.md         # （待补充）Agent 协作流程说明
```

## 知识条目 JSON 格式

### 原始条目（knowledge/raw/）

```json
{
  "id": "<uuid>",
  "title": "文章或项目标题",
  "source_url": "https://github.com/... 或 https://news.ycombinator.com/...",
  "source_type": "github_trending | hacker_news",
  "summary": "AI 分析生成的一句话摘要",
  "tags": ["LLM", "Agent", "RAG"],
  "status": "raw",
  "collected_at": "2026-04-19T10:30:00Z"
}
```

### 整理后文章（knowledge/articles/）

```json
{
  "id": "<uuid>",
  "title": "文章标题",
  "source_url": "原始来源 URL",
  "summary": "结构化摘要（2-5 段）",
  "tags": ["LLM", "Fine-tuning"],
  "status": "published",
  "collected_at": "2026-04-19T10:30:00Z",
  "processed_at": "2026-04-19T11:00:00Z",
  "distributed_to": ["telegram", "feishu"]
}
```

## Agent 角色概览

| 角色 | 职责 | 输入 | 输出 |
|---|---|---|---|
| **采集 Agent** | 定时拉取 GitHub Trending / Hacker News 的 AI 相关内容，去重后写入 JSON | RSS / HTML 页面 | `knowledge/raw/<id>.json` |
| **分析 Agent** | 读取 raw JSON，调用大模型生成摘要、标签、分类 | `knowledge/raw/*.json` | 更新后的 JSON（含 summary、tags） |
| **整理 Agent** | 将多篇相关文章合并、去重、改写为 Markdown 文章 | 聚合后的 JSON 条目 | `knowledge/articles/<id>.md` |

## 红线（绝对禁止）

- **禁止裸 `print()`**——必须使用 `logging`
- **禁止硬编码敏感信息**——API Key、Token、Secret 等一律走 `.env`，禁止提交到版本库
- **禁止覆盖已有条目**——只追加或更新 `status` 字段，不删除原始数据
- **禁止裸 `except:`**——捕获具体异常类型，禁止空 `except` 块
- **禁止修改 knowledge/raw/ 为其他格式**——Raw 入口只接受 JSON
- **禁止在 Agent 中直接写业务逻辑**——编排走 LangGraph，工具调用封装在 `.opencode/skills/`
