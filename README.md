# Portable Claude 配置包

当前环境(全局 `~/.claude` + 本项目 `.claude`)的可移植快照,**拉取即用**,可放进任意项目根目录。
生成时**不改动**任何现有环境;仅做只读拷贝。

## 内容(`./.claude/`)

| 目录/文件 | 来源 | 说明 |
|---|---|---|
| `agents/` (81) | 全局 + 项目级合并 | 子代理定义 |
| `commands/` (76) | 全局 | 斜杠命令 |
| `skills/` (186) | 全局 + 项目级合并 | 技能 |
| `rules/` | 全局 | 编码规范 |
| `scripts/` | 全局 | 钩子/命令依赖的脚本 |
| `plugins/` | 全局 | 插件(已去除 `cache/`) |
| `node_modules/` | 全局 | 脚本运行依赖 |
| `settings.json` | 全局 | 主配置(钩子、模型等),为生效配置 |
| `settings.project.json` | 项目级 | 原项目 `.claude/settings.json`,供参考/手动合并 |

## 已排除(不打包)

- 所有 **memory**:`*/memory/`、`MEMORY.md`、`memory.json`
- **凭证/历史/会话状态**:`.credentials.json`、`history.jsonl`、`*.log`、
  `sessions/`、`session-data/`、`session-env/`、`shell-snapshots/`、
  `file-history/`、`projects/`、`telemetry/`、`metrics/`、`tasks/`、`ide/`
- **缓存**:`cache/`、`paste-cache/`、`backups/`、`plugins/cache/`
- 机器本地:`settings.local.json`、`*.longhand-backup`

## 使用方式

### 方式 A — 作为项目级配置(推荐,作用域仅限该项目)

```bash
cp -r .claude-portable/.claude <目标项目根>/.claude
```

`settings.json` 内唯一的绝对路径已改为 `${CLAUDE_PROJECT_DIR}`,
放进任意项目根目录均可正确解析。

### 方式 B — 作为用户级配置(全局生效)

```bash
cp -r .claude-portable/.claude/* ~/.claude/
```

> 注:方式 B 下 `${CLAUDE_PROJECT_DIR}` 仍指向当前打开的项目根,
> karpathy-guidelines 钩子需该项目内存在对应 skill;若想全局固定,
> 可把该路径改回 `~/.claude/skills/karpathy-guidelines/SKILL.md`。

## 注意

- 项目级与全局 `settings.json` 在真实运行时是分层合并的。本包为「一份目录」
  保留了全局 `settings.json` 为生效项,项目配置另存为 `settings.project.json`,
  需要时自行合并 `permissions` / `hooks` 等字段。
- 包大小约 116M,主要来自 `plugins/` 与 `node_modules/`;若目标环境不需要,
  可删除这两个目录以瘦身至约 6M。
