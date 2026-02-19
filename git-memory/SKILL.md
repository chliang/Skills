---
name: git-memory
description: '将当前任务上下文固化为带语义标签的 Git 提交，用于后续会话恢复上下文。当用户说"保存上下文"、"固化记忆"、"存档当前工作"或 "git memory" 时触发。此 Skill 需要使用 Bash、Read、Write 工具来分析 Git 状态、生成结构化提交消息并执行提交。'
---

# Git Memory Skill - 上下文固化工具

## 概述

Git Memory Skill 用于将当前会话的工作上下文固化为 Git 提交，创建"长期记忆"供后续会话恢复使用。

### 核心价值

- **上下文持久化**: 将 AI 对话中的决策和代码变更保存为 Git 历史
- **可追溯性**: 通过 `git log` 查找之前的决策和实现细节
- **团队共享**: 项目级 Skill 可通过 Git 团队共享

## 触发词

- "保存上下文"
- "固化记忆"
- "存档当前工作"
- "git memory"
- "记忆当前状态"

## 执行流程

### 1. 检查 Git 状态

```bash
git status --porcelain
git branch --show-current
```

### 2. 分析变更内容

```bash
# 获取暂存区差异
git diff --staged

# 获取工作区差异
git diff
```

**分析应包含:**
- 当前任务摘要（用户正在做什么）
- 关键决策点（为什么这样做）
- 涉及的文件和变更

### 3. 生成结构化提交消息

```
[MEM] {任务摘要}

决策:
- {决策点1: 原因}
- {决策点2: 原因}

上下文:
- 分支: {branch-name}
- 文件: {changed-files}
- 时间: {timestamp}
```

### 4. 执行提交

```bash
git add .
git commit -m "[MEM] ..."
```

### 5. 返回结果

```
✅ 上下文已固化！

提交哈希: {short-hash}
分支: {branch-name}

查看记忆:
  git log --grep="\[MEM\]" --oneline

恢复上下文:
  git show {commit-hash}
```

## 提交消息模板

### 示例 1: 功能开发后保存

```
[MEM] 完成用户认证模块 JWT 实现

决策:
- 采用 HS256 算法（而非 RS256），因为单服务部署无需非对称加密
- 令牌有效期设为 2 小时，平衡安全性与用户体验
- 使用 HTTP-Only Cookie 存储，防止 XSS 攻击

上下文:
- 分支: feature/auth
- 文件: src/auth/jwt.ts, src/auth/middleware.ts
- 时间: 2026-02-08 14:30
```

### 示例 2: Bug 修复后保存

```
[MEM] 修复登录后 session 丢失问题

决策:
- 问题根因：响应头 Set-Cookie 的 SameSite 属性缺失
- 解决方案：在 cookie 配置中显式设置 SameSite=Lax
- 不采用 Strict 模式，避免影响外部链接跳转登录

上下文:
- 分支: fix/session-loss
- 文件: src/auth/session.ts
- 时间: 2026-02-19 15:45
```

### 示例 3: 架构决策保存

```
[MEM] 数据库迁移方案确定

决策:
- 选择 Prisma ORM 而非 TypeORM，因类型安全更好
- 迁移策略：增量迁移，先新建表再迁移数据
- 回滚方案：保留旧表 30 天，命名后缀 _old

上下文:
- 分支: main
- 文件: prisma/schema.sql, docs/migration-plan.md
- 时间: 2026-02-08 16:00
```

## 高级用法

### 查找历史记忆

```bash
# 列出所有上下文保存记录
git log --grep="\[MEM\]" --oneline

# 查看特定记忆的详情
git show <commit-hash>

# 搜索特定关键词的记忆
git log --grep="\[MEM\]" --grep="JWT" --all-match
```

### 恢复上下文

当新会话开始时，可以通过以下命令恢复之前的上下文：

```bash
# 获取最近的记忆
git log -1 --grep="\[MEM\]"

# 查看完整上下文
git show $(git log -1 --grep="\[MEM\]" --format=%H)
```

### 标签重要决策

```bash
# 为重要决策打标签
git tag decision-jwt-implementation <commit-hash>

# 列出所有决策标签
git tag -l "decision-*"
```

## 与 Personal Skills 的区别

| 特性 | Project Skills | Personal Skills |
|------|---------------|-----------------|
| 位置 | `./.claude/skills/` | `~/.claude/skills/` |
| 适用范围 | 仅当前项目 | 所有项目 |
| Git 管理 | 提交到项目仓库 | 可单独管理 |
| 团队共享 | ✅ 是 | ❌ 否 |

**本项目使用 Project Skills**，因此 `.claude/skills/` 目录会被提交到 Git 仓库，团队成员拉取后即可使用相同的上下文保存规范。

## 注意事项

1. **避免频繁提交**: 不要每次小改动都保存，应在完成一个有意义的工作单元后保存
2. **决策清晰**: "决策"部分应说明"为什么"而非"是什么"
3. **可搜索性**: 使用清晰的关键词，便于后续搜索

## Git 安全协议

- **禁止** 运行破坏性命令（--force、hard reset）
- **禁止** 修改已推送的 `[MEM]` 提交
- **禁止** 跳过 pre-commit hooks
