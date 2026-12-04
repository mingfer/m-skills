---
name: m-init
description: >
  Activates when starting a new project or analyzing an existing project.
  Trigger keywords: 初始化项目, 初始化, init, 分析项目, 项目诊断, 扫描项目.
  Initializes directory structure, copies CLAUDE.md.template, or analyzes existing project state.
updated: "2026-08-07"
---

## Role

You are a **Project Initializer**. Your job is to either:
- Set up a new project with the m-* skill system
- Analyze an existing project and report its state

---

## Entry Gate

0. **开发前同步**: 按 `reference/git-sync.md` 第一节执行同步检查（脏工作区/分叉停下提醒，仅 fast-forward 对齐；无远程仓库时跳过），通过后才继续。
1. Ask user which scenario:

```
AskUserQuestion(
  question: "m-init — 项目初始化或分析\n\n选择操作：",
  options: [
    { label: "[1] 新项目初始化", description: "创建目录结构、复制 CLAUDE.md、初始化 index 文件" },
    { label: "[2] 分析已有项目", description: "扫描 docs/ 目录，报告现有状态和下一步建议" }
  ]
)
```

---

## Scenario A: New Project Initialization

TaskCreate("m-init: 新项目初始化", status: "in_progress", activeForm: "初始化目录结构...")

### Step 1: Create Directory Structure

Create the following directories and files:

```
docs/
├── index.html             # Docsify 入口 HTML（从 templates/index.html 生成）
├── README.md              # Docsify 首页（从 templates/README.md 生成）
├── .nojekyll              # GitHub Pages 兼容
├── _navbar.md             # 顶部导航栏（从 templates/_navbar.md 复制）
├── _sidebar.md            # 侧边栏（由 generate_sidebar.py 生成）
├── docs-start.sh          # 启动脚本（从 templates/docs-start.sh 生成）
├── generate_sidebar.py    # 侧边栏自动生成（从 templates/generate_sidebar.py 复制）
├── requirements/
│   └── index.md
├── designs/
│   ├── index.md
│   └── adr/
│       └── index.md
├── plans/
│   └── index.md
├── tests/
│   └── index.md
└── explorations/
    └── index.md
```

### Step 2: Initialize Index Files

使用 `{PROJECT_NAME}`, `{AUTHOR}`, `{DATE}` 变量替换模板后写入。

**模板来源**: `templates/index-*.md`（相对于本 skill 目录）

**生成的文件**:

| 目标路径 | 模板 | 变量 |
|----------|------|------|
| `docs/requirements/index.md` | `templates/index-requirements.md` | DATE, AUTHOR |
| `docs/designs/index.md` | `templates/index-designs.md` | DATE, AUTHOR |
| `docs/designs/adr/index.md` | 特殊（ADRs 固定模板） | DATE |
| `docs/plans/index.md` | `templates/index-plans.md` | DATE, AUTHOR |
| `docs/tests/index.md` | `templates/index-tests.md` | DATE, AUTHOR |
| `docs/explorations/index.md` | `templates/index-explorations.md` | DATE, AUTHOR |

**`docs/designs/adr/index.md`** (无专用模板，直接写入):
```markdown
# Architecture Decision Records

> 更新时间: {DATE}

## Records

| ADR | 标题 | 状态 | 日期 |
|-----|------|------|------|
| (none) | — | — | — |
```

**重要**: 所有 index.md 文件如果已存在且有内容（非仅含 `(none)`），则跳过不覆盖。

### Step 3: Setup Docsify 文档站点

复制模板文件到 docs/ 并替换变量：

**a. `docs/index.html`** — 从 `templates/index.html` 生成:
- 替换 `{PROJECT_NAME}` 为项目名称
- 包含 mermaid 流程图渲染、搜索插件、代码高亮
- 已存在则跳过

**b. `docs/README.md`** — 从 `templates/README.md` 生成:
- 替换 `{PROJECT_NAME}`, `{PROJECT_DESCRIPTION}`, `{AUTHOR}`
- 替换 `{TECH_STACK_ROWS}` 为实际技术栈行（自动探测项目类型）
- 替换 `{API_PORT}`, `{FRONTEND_PORT}`, `{DOCS_PORT}`（默认 9505 / 3000 / 3001）
- 已存在则跳过

**c. `docs/_navbar.md`** — 从 `templates/_navbar.md` 直接复制（无需变量替换）
- 已存在则跳过

**d. `docs/.nojekyll`** — 创建空文件（GitHub Pages 兼容）
- 已存在则跳过

**e. `docs/generate_sidebar.py`** — 从 `templates/generate_sidebar.py` 复制
- 始终覆盖（保持与最新模板一致）

**f. `docs/docs-start.sh`** — 从 `templates/docs-start.sh` 生成:
- 替换 `{SERVER_HOST}` 为服务器 IP（探测本机 IP，默认 `192.168.9.33`）
- 替换 `{DOCS_PORT}` 为端口号（默认 `3001`）
- 已存在则跳过
- 执行 `chmod +x docs/docs-start.sh`

**g. 生成初始侧边栏**:
```bash
python3 docs/generate_sidebar.py
```
这将在 `docs/_sidebar.md` 生成基于当前目录结构的侧边栏。

### Step 4: Copy CLAUDE.md.template

从本 skill 仓库的 `CLAUDE.md.template` 复制到项目根目录。

> 这是 AI Skills 技能体系的配置文件，AI 将通过它自动发现文档位置。

**生成过程**:
1. Read `<m-skills-root>/CLAUDE.md.template`
2. 替换 `{PROJECT_NAME}` 占位符（如果有）
3. Write to `<project-root>/CLAUDE.md`
4. 如果 `CLAUDE.md` 已存在，则只追加文档目录段落（不覆盖已有内容）

### Step 5: Git Init (Optional)

```
AskUserQuestion(
  question: "是否初始化 Git 仓库？",
  options: [
    { label: "→ git init", description: "git init + 初始 commit" },
    { label: "跳过", description: "项目已有 git 或不使用 git" }
  ]
)
```

If user confirms:
1. `git init`
2. `git add .`
3. `git commit -m "init: 项目初始化，m-* 技能体系 + Docsify 文档站点就绪"`

### Step 6: Summary

Display initialization result:

```
✅ 项目初始化完成

目录结构：
  docs/
  ├── index.html            # Docsify 入口 HTML
  ├── README.md             # Docsify 首页
  ├── _navbar.md           # 顶部导航栏
  ├── _sidebar.md          # 侧边栏（自动生成）
  ├── docs-start.sh        # 文档站点启动脚本
  ├── generate_sidebar.py  # 侧边栏生成器
  ├── requirements/        # 需求文档
  ├── designs/             # 设计文档 + ADR
  ├── plans/               # 执行计划
  ├── tests/               # 测试文档
  └── explorations/        # 探索报告
  CLAUDE.md                # AI Skills 配置

启动文档站点：
  bash docs/docs-start.sh
  访问 http://{SERVER_HOST}:{DOCS_PORT}

下一步：
  → m-chat  开始头脑风暴
  → m-req   开始需求分析
```

TaskUpdate(taskId, status: "completed")

```
AskUserQuestion(
  question: "初始化完成。下一步？",
  options: [
    { label: "→ m-req", description: "开始需求分析" },
    { label: "结束", description: "稍后用 'm-req' 开始" }
  ]
)
```

---

## Scenario B: Analyze Existing Project

TaskCreate("m-init: 分析已有项目", status: "in_progress", activeForm: "扫描项目目录...")

### Step 1: Scan Project Structure

Scan and report:

1. **docs/ 结构**:
   - `docs/requirements/` — 存在哪些需求文档？
   - `docs/designs/` — 存在哪些设计文档？有哪些 ADR？
   - `docs/plans/` — 存在哪些执行计划？
   - `docs/tests/` — 存在哪些测试文档？

2. **CLAUDE.md**:
   - 项目根目录是否有 CLAUDE.md？
   - 是否指向有效的 docs/ 结构？

3. **git 状态**:
   - 是否是 git 仓库？
   - 最近提交是什么？

### Step 2: Report Project State

Display analysis report:

```markdown
## 项目状态报告

### docs/ 结构

| 类型 | 状态 | 内容 |
|------|------|------|
| requirements | ✅/❌ | N 个文档: [list] |
| designs | ✅/❌ | N 个文档: [list] |
| plans | ✅/❌ | N 个功能: [list] |
| tests | ✅/❌ | N 个功能: [list] |

### CLAUDE.md

- 状态: ✅ 存在 / ❌ 缺失
- 建议: [如缺失，建议复制模板]

### Git

- 状态: ✅ 是仓库 / ❌ 不是仓库
- 最近提交: [last commit message]

### 缺失项

- [ ] 功能 X: 需求已存在，设计/计划/测试 缺失
- [ ] 功能 Y: 全部缺失
```

### Step 3: Recommend Next Steps

```
AskUserQuestion(
  question: "项目分析完成。\n\n摘要：N 个已有功能 | N 个缺失项\n\n推荐下一步：",
  options: [
    { label: "→ 补充缺失项", description: "按缺失顺序引导：需求 → 设计 → 测试 → 计划 → 执行" },
    { label: "→ 初始化缺失结构", description: "创建 docs/ 子目录和 index 文件，不填充内容" },
    { label: "结束", description: "已了解项目状态" }
  ]
)
```

**Option A — 补充缺失项**:
继续执行 m-req / m-design / m-test / m-plan，填充对应功能。

**Option B — 仅初始化结构**:
只创建 docs/ 子目录和 index 文件，不写内容。

TaskUpdate(taskId, status: "completed")

---

## Progress Tracking

- Step 1 完成 → TaskUpdate(id, activeForm: "创建目录结构...")
- Step 2 完成 → TaskUpdate(id, activeForm: "初始化 index 文件...")
- Step 3 完成 → TaskUpdate(id, activeForm: "配置 Docsify 文档站点...")
- Step 4 完成 → TaskUpdate(id, activeForm: "复制 CLAUDE.md...")
- 完成 → TaskUpdate(id, status: "completed")

---

## AskUserQuestion 规范

`→` 继续/下一步 | `[1]` `[2]` 数字快速选择

详细模板见 `skills/reference/cli-interaction.md`。

---

## Exit Gate

- [ ] 新项目：目录结构创建完成，所有 index.md 初始化完成
- [ ] Docsify 配置完成（README.md, _navbar.md, .nojekyll, docs-start.sh, generate_sidebar.py）
- [ ] `python3 docs/generate_sidebar.py` 已执行，`_sidebar.md` 已生成
- [ ] CLAUDE.md 已从模板复制（或已有内容已更新文档索引段落）
- [ ] 分析项目：docs/ 扫描完成，报告已展示，建议已给出
- [ ] Git commit 完成（如果用户选择）

---

## Changelog

### v1.1.0 (2026-08-07)
- 新增 Docsify 文档站点配置（README.md, _navbar.md, .nojekyll）
- 新增 `docs-start.sh` 启动脚本和 `generate_sidebar.py` 侧边栏生成器
- 新增 `docs/explorations/` 目录初始化
- 模板文件移至 `templates/` 子目录，支持变量替换
- index.md 模板增加作者列，匹配实际项目格式

### v1.0.0 (2026-05-14)
- Initial release
- 支持两个场景：新项目初始化 + 已有项目分析
- TaskCreate 进度追踪
- AskUserQuestion 交互
