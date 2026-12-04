---
slug: m-skills
description: >
  面向 Claude Code 的 AI 技能体系，覆盖完整研发链路：m-chat 创意探索、m-init 项目初始化、
  m-req 需求分析、m-design 技术设计、m-test 测试工程、m-plan 任务规划、m-execute 执行调度、
  m-docs 文档构建、m-fix 快速修复、m-code-reviewer 代码审查。
  产出统一落在项目 docs/ 目录（explorations/requirements/designs/plans/tests），
  支持 AsciiDoc + Word 文档导出。适用于需要规范化研发流程与 AI 协同开发的项目。
---

# m-skills

面向 Claude Code 的 AI 技能体系，覆盖从创意探索到交付物导出的完整研发链路。

## 技能列表

| 技能 | 职责 | 输出 |
|------|------|------|
| `m-chat` | 创意探索：头脑风暴、初步分析 | `docs/explorations/` |
| `m-init` | 项目初始化 / 已有项目分析 | 目录结构 + CLAUDE.md |
| `m-req` | 需求分析：What + Why + What NOT | `docs/requirements/` |
| `m-design` | 技术设计：How + How NOT + Boundaries | `docs/designs/` |
| `m-test` | 测试工程：测试计划与测试用例 | `docs/tests/` |
| `m-plan` | 任务规划：任务拆分与资源清单 | `docs/plans/` |
| `m-execute` | 执行调度：子代理调度与质量评审 | `docs/plans/`（执行记录） |
| `m-docs` | AsciiDoc 专业文档构建 + Word 导出 | `docs/` + Word `.docx` |
| `m-fix` | 快速修复：简单 bug、字段、文案、样式 | 直接修改 |
| `m-code-reviewer` | 代码审查：提交前质量与安全检查 | 审查意见 |

## 开发流程

```
想法萌芽 → m-chat（创意探索）
    ↓
想法清晰 → m-req（需求分析）
    ↓
完成需求 → m-design（技术设计）
    ↓
完成设计 → m-test（测试工程）
    ↓
完成测试 → m-plan（任务规划）
    ↓
完成计划 → m-execute（执行调度）

任何阶段 → m-docs（输出 Word 文档）
任何简单修改 → m-fix（快速修复）
提交前 → m-code-reviewer（代码审查）
```

## 项目集成

采用本技能体系的项目，将 `CLAUDE.md.template` 复制到项目根目录 `CLAUDE.md`，
项目 AI 会自动发现需求、设计、测试、计划文档的位置。
