---
name: merge-folders
description: Incrementally merge source folder into target folder. Auto-copies new files and overwrites modified files. Conflicts left for external tools (e.g. SVN) to resolve.
---

# Incremental Folder Merge

将 source 文件夹的改动合并到 target 文件夹，免去手动逐文件复制覆盖。

**核心原则：直接复制覆盖，不做冲突决策。冲突交给 SVN 等管理工具后续处理。**

## When to use

- 将 preview 分支的文件同步到 main 工作副本
- 任何需要把一个目录的改动批量覆盖到另一个目录的场景

## Workflow

### Step 1: Identify the merge parameters

Ask the user (if not already provided):
1. **Source folder** — 改动来源（如 preview 分支 checkout）
2. **Target folder** — 合并目标（如 main 分支 checkout）
3. **File filter** (optional) — glob patterns to include/exclude

### Step 2: Diff analysis

```bash
diff -rq <source> <target> --exclude='.svn' --exclude='.git' --exclude='__pycache__' --exclude='*.pyc' --exclude='*.o' --exclude='*.obj'
```

分类统计：

| Category | Action |
|---|---|
| **Source-only** | 复制到 target |
| **Modified** | 覆盖 target |
| **Target-only** | 不触碰 |
| **Identical** | 跳过 |

展示摘要：
```
复制 (source-only):  N files
覆盖 (modified):     N files
保留 (target-only):  N files
跳过 (identical):    N files
```

### Step 3: Execute

直接执行，无需逐文件确认：

1. `mkdir -p` 创建缺失的父目录
2. `cp -p` 复制 source-only 文件到 target
3. `cp -p` 覆盖 modified 文件到 target

### Step 4: Summary

报告执行结果：
```
已复制:  N 个新文件
已覆盖:  N 个修改文件
已保留:  N 个 target 独有文件
已跳过:  N 个相同文件
```

如有冲突，提示用户在 SVN/Git 等工具中查看和解决。

## Important rules

- 直接复制覆盖，不做冲突决策
- Target-only 文件永远不触碰
- `cp -p` 保留权限和时间戳
- `mkdir -p` 确保目标目录存在
