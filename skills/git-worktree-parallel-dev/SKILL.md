---
name: git-worktree-parallel-dev
description: Use when working on multiple features or branches simultaneously in the same Git project, or when a hotfix is needed without interrupting current development. Triggers on: parallel feature development, multi-session Claude Code, IDEA multi-window, hotfix while in-progress work exists.
---

# Git Worktree 并行开发工作流

## Overview

`git worktree` 是 Git 原生命令（Git 2.5+），允许同一仓库在多个目录同时 checkout 不同分支。配合 IntelliJ IDEA 多窗口和 Claude Code 多实例，实现真正的并行开发。

**核心原则：** 每个需求对应一个 worktree 目录，文件系统完全隔离，共享同一份 `.git` 历史。

---

## 前置准备（每个项目只做一次）

```bash
echo ".worktrees/" >> .gitignore
git add .gitignore && git commit -m "chore: ignore worktrees directory"
```

---

## 开始新需求

```bash
# 1. 创建 worktree（同时新建分支）
git worktree add .worktrees/feature-a -b feature/feature-a

# 2. 基于已有分支创建
git worktree add .worktrees/hotfix hotfix/bug-123
```

IDEA 打开：`File → Open → 选择 .worktrees/feature-a → New Window`

第一次打开需重新配置 JDK + 等待索引，之后秒开（IDEA 复用配置）。

---

## 并行工作

```
IDEA 窗口 1：主项目 (main)        → claude（终端 1）
IDEA 窗口 2：.worktrees/feature-a → claude（终端 2）
IDEA 窗口 3：.worktrees/feature-b → claude（终端 3）
```

每个 IDEA 窗口和 Claude Code 实例完全独立，上下文互不干扰。

---

## 紧急 Hotfix（最典型场景）

```bash
# 无需 stash，无需切换分支，不打断当前开发
git worktree add .worktrees/hotfix -b hotfix/critical-bug
# IDEA 新窗口修复 → push → PR → 合并
git worktree remove .worktrees/hotfix
```

---

## 完成后合并与清理

```bash
# 在 worktree 目录提交推送
cd .worktrees/feature-a
git add . && git commit -m "feat: ..." && git push origin feature/feature-a

# 回主目录合并（或走 PR 流程）
cd /your/project
git merge feature/feature-a

# 清理
git worktree remove .worktrees/feature-a
git branch -d feature/feature-a   # 可选
```

---

## 常用命令速查

| 命令                                  | 说明                     |
| ------------------------------------- | ------------------------ |
| `git worktree list`                   | 查看所有 worktree 及分支 |
| `git worktree add <路径> -b <新分支>` | 创建（新建分支）         |
| `git worktree add <路径> <已有分支>`  | 创建（已有分支）         |
| `git worktree remove <路径>`          | 删除                     |
| `git worktree prune`                  | 清理残留记录             |

---

## 注意事项

- **同一分支不能在两个 worktree 同时 checkout**（Git 保护机制）
- **依赖需单独安装**：每个 worktree 目录需独立执行 `npm install` / `mvn install` 等（Maven `~/.m2` 缓存共享，速度不慢）
- **IDEA 内存**：多窗口并行建议 16GB+ 内存
- **Recent Projects**：IDEA 会记住每个 worktree 路径，下次直接从 Recent Projects 打开
- **多 Claude 会话**：多个 `claude` 实例各自独立，不共享上下文，修改同一文件会互相覆盖——务必配合 worktree 隔离
