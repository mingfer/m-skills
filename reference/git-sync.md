# Git 同步与收尾规范（共享参考）

> 各 m-* 技能共享此文档。Entry Gate 引用本文档执行"开发前同步"；收尾环节引用本文档执行"变更说明 → 合并 → 清理"。
> 本文档只定义流程与提示语，不代开发者决策。

## 一、开发前同步（Entry Gate 引用）

技能启动时（Entry Gate 第一步）执行以下检查，全部通过后才继续后续步骤：

```bash
# 1. 脏工作区检查
git status --porcelain

# 2. 获取远端最新
git fetch origin

# 3. 与远端对比（以 origin/main 为基线）
git rev-list --left-right --count HEAD...origin/main
# 输出 "left<TAB>right"：left = 本地独立提交数，right = 远端独立提交数
```

### 三种状态与处理

| 状态 | 判定 | 处理 |
|------|------|------|
| 脏工作区 | `git status --porcelain` 非空 | **停下提醒**：请先提交或暂存未提交变更，不自动 stash。等待开发者处理后重新检查 |
| 已同步 | left=0, right=0 | 继续 |
| 远端领先 | left=0, right>0 | 自动 fast-forward：`git merge --ff-only origin/main`。若 ff-only 失败视为分叉 |
| 本地领先 | left>0, right=0 | 提示本地有未推送提交，继续（不自动 push） |
| **真分叉** | left>0, right>0 | **停下提醒，只提示不代选**（见下） |

### 分叉提示（只提示不代选）

检测到真分叉时，展示分叉状况并等待开发者决策，**不执行任何 merge/rebase/push**：

```markdown
⚠️ 本地与远端已分叉：
- 本地独立提交: <left> 个（git log origin/main..HEAD --oneline）
- 远端独立提交: <right> 个（git log HEAD..origin/main --oneline）

请决策如何处理（系统不代选）：
- 本地领先提交先推送
- 基于 origin/main 做 merge
- 基于 origin/main 做 rebase
- 其他处理方式
```

### 说明

- worktree 场景：worktree 内执行 fetch + 对比即可，无需在 worktree 中 checkout main
- 无远程仓库（仅本地仓）：跳过同步检查，直接继续
- 所有 m-* 技能 Entry Gate 均引用本节（纯文档工作也产生提交，基线过时同样有害）

## 二、收尾变更说明（收尾环节引用）

适用：m-execute（Phase 7）、m-fix（Step 5）、m-chat（Exit Gate）。

**顺序固定为：生成变更说明 → 合并到主干 → 清理现场。** 无推送/MR 环节。

### 生成完整变更说明

合并到主干**之前**，汇总本次从起点（worktree 分支创建点）以来的全部提交与改动：

```bash
git log <merge-base>..HEAD --oneline
git diff <merge-base>..HEAD --stat
```

变更说明必须包含四部分：

1. **变更清单**：改动文件列表（按模块分组）+ 每项的一句话说明
2. **改动理由**：为什么做这些改动（对应需求/探索结论/修复根因）
3. **测试情况**：已执行的验证、审查结论、未覆盖的部分
4. **遗留事项**：未解决的问题、后续建议

变更说明在对话中完整展示给开发者，并作为合并提交信息（`-m` 正文）的依据。

### 合并到主干

按各技能自身的合并步骤执行（ExitWorktree → git merge → 清理），变更说明并入合并提交信息。

### 清理现场

```bash
git worktree remove <WORKTREE_PATH>
git branch -d <WORKTREE_BRANCH>
```

## Changelog

### v1.0.0 (2026-11-20)
- Initial release
- 一、开发前同步：脏工作区/分叉停下提醒，仅 fast-forward 自动对齐，真分叉只提示不代选
- 二、收尾变更说明：变更清单/改动理由/测试情况/遗留事项 → 合并 → 清理，无推送环节
