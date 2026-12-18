# Atlas Content Pipeline — 知识库到网站的内容 ETL 管道

> **把知识库笔记转换为结构化网站文章** — 解析 GetNote 导出的 Markdown 笔记，筛选候选、生成并校验 frontmatter，输出可交给 Astro 等静态站点使用的文章草稿。

[![CI](https://github.com/shengdabai/atlas-content-pipeline/actions/workflows/ci.yml/badge.svg)](https://github.com/shengdabai/atlas-content-pipeline/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)

## 产品简介

Atlas Content Pipeline 是一个单文件 Python 命令行工具，面向内容创作者和教育平台开发者。它读取一份 GetNote 知识库导出的 Markdown 文件，完成以下步骤：

1. 按标题行拆出独立笔记。
2. 按关键词权重给笔记打分，选出候选（默认偏向 HSK 1-3 和日常中文内容）。
3. 用模型或本地规则生成分类、HSK 级别、标签、摘要等 frontmatter。
4. 在本地校验 frontmatter，不合格的笔记跳过并记录原因。
5. 按分类目录写出 Markdown 文章，并生成 manifest。

当前的分类、受众和意图取值都围绕中文学习内容设计（见 [`schema/article-frontmatter.schema.json`](schema/article-frontmatter.schema.json)）。

**适合谁用：**
- 教育平台开发者：批量将教学笔记转为网站文章草稿
- 内容创作者：结构化整理知识库内容
- 个人博客作者：自动化内容分类和标签管理

## 核心功能

- **解析导出**：识别 `## <编号>. <标题> {#note-<编号>} | 标签: a, b | 创建: <日期>` 形式的标题行，标签和创建时间可省略
- **候选筛选**：`--selection p0-seed`（默认）按关键词打分排序；`first` 取前 N 条；`ids` 按 `--ids 1,5,9` 指定
- **frontmatter 生成**：四种 provider，见下表
- **本地校验**：必填字段、取值枚举、标签数量（3-8 个）和长度、摘要长度（24-220 字符）都在本地检查；校验失败会带着错误信息重试，最多 `--max-retries` 次（默认 2）
- **结构化输出**：分类目录下的 Markdown 文章 + `pilot-manifest.json` + `skipped.json`
- **配置设计参考**：提供 `config.yaml.example`；配置文件加载尚未实现

## 技术架构

```
GetNote 导出 → parse_export → select_notes（打分） → provider 生成 JSON
                                                         ↓
                                     validate_frontmatter（失败则重试 / 跳过）
                                                         ↓
                       <output-dir>/<category>/<slug>--note-<编号>.md + manifests/
```

### Provider 模式

| 模式 | 说明 | 外部调用 |
|------|------|---------|
| `auto`（默认） | 本机能找到 `claude` 命令时用 `claude-cli`；否则有 `ANTHROPIC_API_KEY` 时用 `anthropic-api`；都没有时用 `heuristic` | 取决于选中的模式 |
| `anthropic-api` | 用 `urllib` 直接调用 Anthropic Messages API | 需要 `ANTHROPIC_API_KEY`，会发送笔记内容，产生 API 费用 |
| `claude-cli` | 调用本机 `claude -p`，关闭工具、MCP、斜杠命令和会话持久化，并传入 JSON Schema | 使用本机 Claude CLI 的账号，会发送笔记内容 |
| `heuristic` | 本地关键词规则 | 无，推荐入门和验证流程时使用 |

注意：不带 `--provider` 运行时走 `auto`。如果你装了 Claude CLI，它会被优先使用。只想本地试跑时请显式写 `--provider heuristic`。

## 快速开始

### 环境要求

- Python 3.9+（CI 使用 3.11）；运行时只用标准库，无需 `pip install`
- `ANTHROPIC_API_KEY` 环境变量（仅 `anthropic-api` 模式需要）
- Claude CLI（仅 `claude-cli` 模式需要）

### 运行示例

从仓库根目录运行。先把 GetNote 导出的 Markdown 放到 `input/getnote-export.md`，或用 `--source` 指向现有导出文件。仓库不附带导出文件；首次试用请使用虚构或已脱敏的笔记。

`--dry-run` 只读取输入，并把候选笔记的编号、标题、标签和分数以 JSON 打印到终端；不调用模型，也不创建输出文件。`heuristic` 在本机运行，默认写入 `output/pilot`；可用 `--output-dir` 指定空目录。模型模式会将用于分类的笔记内容（正文默认截取前 6500 字符，可用 `--max-body-chars` 调整）交给相应的模型服务，不要用含敏感信息的导出试跑。

```bash
# 准备一条虚构笔记
mkdir -p input
printf '## 1. 日常问候 {#note-1} | 标签: 日常, 口语 | 创建: 2024-01-01\n\n你好吗？今天天气怎么样。\n' > input/getnote-export.md

# Dry-run：解析 + 选择候选（不写入文件）
python3 scripts/getnote_frontmatter_pipeline.py --dry-run --limit 30

# Heuristic 模式：30 条试点运行（无需 API Key）
python3 scripts/getnote_frontmatter_pipeline.py \
  --provider heuristic --limit 30 --selection p0-seed

# LLM 模式：30 条试点 + Claude 推理 frontmatter（会产生 API 调用）
python3 scripts/getnote_frontmatter_pipeline.py \
  --provider anthropic-api --limit 30 --selection p0-seed \
  --model claude-sonnet-4-0
```

运行结束后，脚本打印一段 JSON 摘要：使用的 provider、选中数、写出数、跳过数和两个 manifest 的路径。加 `--verbose` 会在 stderr 逐条显示处理进度。

`config.yaml.example` 目前仅作配置设计参考；脚本尚不支持 `--config`。

### 命令行参数

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `--source` | `input/getnote-export.md` | GetNote 导出文件 |
| `--output-dir` | `output/pilot` | 输出目录 |
| `--limit` | `30` | 最多处理多少条 |
| `--selection` | `p0-seed` | `p0-seed` / `first` / `ids` |
| `--ids` | 空 | `--selection ids` 时使用，逗号分隔的整数 |
| `--provider` | `auto` | `auto` / `claude-cli` / `anthropic-api` / `heuristic` |
| `--model` | `claude-sonnet-4-0` | 模型模式使用的模型名 |
| `--max-body-chars` | `6500` | 送入模型的正文最大字符数 |
| `--max-retries` | `2` | 每条笔记的最大尝试次数 |
| `--dry-run` | 关 | 只打印候选，不写文件 |
| `--verbose` | 关 | 打印处理进度 |

### 离线验证

在 macOS、Linux 或 WSL 中运行完整测试（51 个用例，覆盖解析、打分、slug、校验、heuristic 推理、端到端 heuristic 运行和部署脚本）。部署脚本测试会调用 `/bin/bash`，但使用 Docker 替身，不需要运行真实 Docker。测试不访问网络。

```bash
python3 -m unittest discover -s tests
```

CI（[`.github/workflows/ci.yml`](.github/workflows/ci.yml)）在 push / PR 到 `main` 时执行：flake8 语法级检查、单元测试、集成测试、Schema JSON 可解析性检查、heuristic dry-run 冒烟测试，然后构建 Docker 镜像。

### 容器运行

容器默认显示帮助后退出。它是一次性批处理工具，没有 HTTP 端口和常驻健康检查。
先构建镜像，再把输入目录以只读方式挂载，显式指定输出目录，例如：

```bash
docker build -t atlas-content-pipeline .
docker run --rm -v "$PWD/input:/data:ro" -v "$PWD/output:/output" \
  atlas-content-pipeline --source /data/getnote-export.md \
  --output-dir /output --provider heuristic --limit 30
```

镜像里没有 Claude CLI；在容器内 `auto` 只会选 `anthropic-api`（需用 `-e ANTHROPIC_API_KEY` 传入）或 `heuristic`。

## 输出格式

```text
output/pilot/
├── hsk-prep/
│   └── hsk-3-chinese-lesson--note-12.md
├── learn-chinese/
│   └── practical-daily-chinese-lesson--note-1.md
└── manifests/
    ├── pilot-manifest.json   # 写出的文章：编号、标题、路径、分类、HSK、标签、优先级
    └── skipped.json          # 跳过的笔记及校验错误
```

文件名由标题生成的 slug 加 `--note-<编号>` 组成；含中文的标题会先转成英文关键词。分类目录只会是 `learn-chinese`、`hsk-prep`、`chinese-for-work`、`china-library`、`notes` 之一。

每篇文章的 frontmatter 示例（heuristic 模式的真实输出）：

```yaml
---
title: "Practical Daily Chinese Lesson"
slug: "practical-daily-chinese-lesson--note-1"
category: "learn-chinese"
hsk_level: null
tags:
  - "mandarin"
  - "chinese-learning"
  - "greetings"
summary: "A practical Chinese learning note covering mandarin, chinese-learning, greetings for daily speaking and beginner-friendly study."
audience: "beginner"
intent: "daily-life"
pilot_priority: "p0"
draft: true
source_note_id: 1
source_title: "日常问候"
source_created_at: "2024-01-01"
source_tags:
  - "日常"
  - "口语"
generated_at: "2026-01-01T12:00:00"
---
```

前 8 个字段（`title` 到 `pilot_priority`）由 provider 生成并经过校验；`slug`、`draft`、`source_*`、`generated_at` 由脚本在本地补上。所有文章都标记为 `draft: true`，正文保持原笔记内容不变。

## 定价

| 计划 | 价格 | 功能 |
|------|------|------|
| 开源版 | ¥0 | 完整功能，支持 heuristic + LLM 模式 |
| SaaS 版 | ¥99/月 | 云端托管 + 多知识库 + API 集成 + Notion/Obsidian 支持 |

> 当前为开源免费工具，SaaS 版规划中，尚未上线。

## 项目结构

```
atlas-content-pipeline/
├── README.md                              # 项目说明
├── LICENSE                                # MIT 开源许可证
├── index.html                             # 静态落地页
├── public/robots.txt                      # 落地页 robots 配置
├── config.yaml.example                    # 配置设计参考（脚本尚未读取）
├── Dockerfile                             # 一次性批处理镜像，入口为主脚本
├── schema/
│   ├── article-frontmatter.schema.json    # frontmatter JSON Schema
│   └── types.py                           # 取值枚举的 Python 常量
├── scripts/
│   ├── getnote_frontmatter_pipeline.py    # 主脚本（解析、打分、provider、校验、写出）
│   └── deploy.sh                          # 构建镜像并做 dry-run 冒烟测试
├── tests/
│   ├── test_pipeline.py                   # 单元测试
│   └── test_integration.py                # heuristic 端到端测试
└── .github/
    ├── FUNDING.yml                        # 赞助配置
    └── workflows/ci.yml                   # GitHub Actions CI
```

`input/` 不在仓库内，需要自己创建；`output/` 已加入 `.gitignore`。

## 配置与数据边界

- 凭证只从环境变量 `ANTHROPIC_API_KEY` 读取，不写入任何文件。
- `heuristic` 和 `--dry-run` 不访问网络。
- `anthropic-api` 和 `claude-cli` 会把笔记标题、来源标签和截断后的正文发送给模型服务。
- 模型输出只用于生成 frontmatter；slug 在本地生成，不采用模型返回的路径或文件名。
- 输出目录中已存在的同名文件会被覆盖。

## 已知限制

- 只支持 GetNote 的这一种 Markdown 导出格式；标题行不匹配的内容会被忽略。
- 打分关键词和分类枚举写死在主脚本里，专为中文学习内容设计，其他领域需要改代码。
- 不读取 `config.yaml`，所有设置都通过命令行参数传入。
- 生成的 `title`、`tags`、`summary` 按设计都是英文（面向英文读者的中文学习站点）；heuristic 模式的结果只适合验证流程，不适合直接发布。
- 校验是脚本内的手写规则，与 JSON Schema 文件保持一致，但没有调用 JSON Schema 校验库。
- CI 中的 `deploy` 任务只在手动触发时运行，它构建镜像并做冒烟测试，不推送镜像，也不部署到任何服务器。

## 技术特点

- **零外部 Python 依赖**：仅使用标准库，`urllib` 直接调用 HTTPS API
- **严格本地验证**：slug 本地生成，不信任模型输出
- **容错设计**：单条笔记失败不影响整体运行，失败原因写入 `skipped.json`
- **内容溯源**：保留原始编号、标题、标签和创建时间，模型只做分类和摘要
- **测试覆盖**：解析、评分、验证、启发式推理、端到端运行和部署脚本均有测试

## 路线图

- [ ] 支持 Notion/Obsidian 知识库导出格式
- [ ] 完整的 YAML/TOML 配置文件加载
- [ ] 更多 ETL 源格式支持
- [ ] SaaS 版本原型设计

## 许可证

本项目采用 [MIT License](LICENSE) 开源。

## 支持项目

如果这个工具对你有帮助，欢迎 [赞助支持](https://github.com/sponsors/shengdabai) ☕

---

**Atlas Content Pipeline** — 把知识库笔记转换为结构化网站文章
