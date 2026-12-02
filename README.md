# memory-manager

> **Pure-prompt persistent memory for AI coding agents** — zero code, zero daemon, zero vector DB.
> 纯提示词实现的持久记忆系统（skill）。记忆放进项目仓库，明文 Markdown，跨 harness 通用。

给 AI 编码助手装上「跨会话的项目记忆」：会话结束不再失忆，项目知识（选型、结论、偏好、踩坑）随仓库沉淀、可 git、可团队共享。

- 系统名：**lite-text-memory** —— 对 ZCode 内建记忆系统（Claude Code Auto-Memory 同源）的纯提示词复刻
- 形态：一个 skill（`SKILL.md` + `references/`）+ 一段常驻规则块 + 项目内 `project-memory/` 目录
- 依赖：只要 harness 会读 `AGENTS.md`/`CLAUDE.md` 且有文件读写工具，即可运行——**没有一行记忆专用代码，没有后台进程，没有检索服务**

## 三层架构

| 层 | 载体 | 职责 |
|---|---|---|
| 常驻规则块 | 项目 `AGENTS.md` 顶部（三模式） | 召回入口：每会话先读索引；写/改/删前先装 skill |
| 索引 | `project-memory/MEMORY.md` | 一行一条指针，**唯一每会话常驻的记忆内容**，行数即 token 成本 |
| 记忆正文 | `project-memory/<slug>.md` | 一条记忆一个文件，按需读取；`[[slug]]` 互链成知识图谱 |

两层渐进披露：索引永远轻（每行 ≤15 字钩子），正文只在相关时读。

## 记忆格式

```markdown
---
name: yaml-for-ai-interfaces
description: 一行摘要——召回时判断相关性的唯一依据
metadata:
  type: user | feedback | project | reference
---

事实正文。feedback/project 型必须带 **Why:** 与 **How to apply:**。

关联记忆用 [[name]] 链接；指向不存在的 slug 是合法的「前向声明」。
```

四种类型：`user`（用户是谁）/ `feedback`（工作方式纠正与确认）/ `project`（不能从代码推出的进行中事实）/ `reference`（外部资源指针）。写入前查重、过禁写关（仓库已记录的不写、一次性上下文不写）、写完**同回合**更新索引。

## 主动写入与快路径（v0.5.0）

解决「读侧硬、写侧软」——不依赖用户每次口头说「记住」，用三层渐进披露驱动当回合主动写入：

1. **三层触发**：`AGENTS.md` 块第 6 条（常驻 1 行指针）→ `MEMORY.md` 头部第④行（每会话压缩清单）→ `SKILL.md` §5 第 0 步（完整判据：环境/工具变化、用户拍板的决策定稿、既有记忆被证伪立即修正、拿不准就问一句）+ **任务收尾自查**。
2. **更新快路径**：小幅原地更新（改既有正文/刷钩子）免装载 skill 与手册，直接 Edit 记忆文件并同回合更新索引；新建/删除/合并/改名仍先读 `references/MANUAL.md`。

## 安装（三步）

1. 把本仓库（或 `skill-install` 方式链接）放入 harness 的技能目录；
2. 把 [`references/AGENTS-snippet.md`](references/AGENTS-snippet.md) 里的 **ON 模式块**整段贴到项目 `AGENTS.md`（Claude Code 用 `CLAUDE.md`）最顶部；
3. 对 AI 说「记住 XXX」——它应写出 `project-memory/<slug>.md` 并同回合在 `MEMORY.md` 加索引行。验收清单见 `references/MANUAL.md` §9。

无 skill 机制的环境：把 `references/MANUAL.md` 拷为 `project-memory/MANUAL.md`，整套系统退化为「规则块 + 记忆目录」，仍完整可用。

## 记忆维护（GC）

三条基础规则，纯提示词实现，状态现场数磁盘（只在 `MEMORY.md` 顶部记一行 `ltm-state v1 | last_gc / snooze / thr`）：

```
1. 多了就整理（条数超阈值 → 合并同主题、重写钩子、清失效）
2. 久了就体检（距上次维护过久 → 抽查旧记忆是否仍成立，只标记不改）
3. 7 天内拒绝了，就不再询问（拒绝一次写 snooze，静音一周）
```

权限边界：合并/改钩子/重排索引自动做；**删除任何记忆文件必须先提案、用户批准**。判定规则见 `SKILL.md` §9，执行手册见 `references/MANUAL.md` §11（含子代理任务书模板）。

## 运行模式

| 模式 | 读索引 | 写记忆 | 适用 |
|---|---|---|---|
| **ON**（默认） | 每会话必读 | ✓ | 记忆密集项目 |
| **LAZY** | 相关时才读 | ✓ | 记忆少、省索引 token |
| **OFF** | ✗（墓碑注释保数据） | ✗ | 暂停使用，随时可恢复 |

另支持**会话级静音**：「本次对话不开启记忆」，不落盘、当次有效。切换 = 对话里说一声，整块替换规则块（文本唯一源在 `references/AGENTS-snippet.md`，防漂移）。团队共享仓库切 OFF/LAZY 会影响协作者，个人临时停用请用静音。

## 跨 harness

| harness | 指令文件 | 内建记忆 | 建议 |
|---|---|---|---|
| ZCode | AGENTS.md / CLAUDE.md | 有 | 先关内建再启用，防双系统并行 |
| Claude Code | CLAUDE.md | 有 | 二选一：要格式主权/跨 harness 一致时用本系统 |
| Codex CLI | AGENTS.md | 无 | 可直接启用 |
| Cursor | AGENTS.md | 已移除 | 本系统恰好补位 |

## Roadmap：全局记忆层（已设计，未实现）

`~/.lite-text-memory/global-memory/` 存跨项目用户级事实（语言偏好、通用习惯），治「同一偏好跨项目重复」。设计已收敛：项目层覆盖全局层、全局索引 ≤15 行红线、升级由重复驱动（第二个项目又用到才升级）、凭据与公司口径不进全局层。

## 配套工具：与 Skill Manager / Skill Memory 配合使用

如果你同时在多个 AI 工具里管理大量 skill（尤其是钉钉 / 飞书 / TAPD / GitHub / CNB 等 CLI 附带的大批 skill），推荐搭配姊妹仓 [**`DeepVite/skill-manager`**](https://github.com/DeepVite/skill-manager) 使用：

- **它解决什么**：用「渐进式披露 + 多层路由 + 工具簇聚类」压扁初始上下文，统一收口多 harness 官方 `skill-creator` 防抢触发，并用 `~/.agents/skills/` 单一枢纽让多工具共享同一份源码（可直接用它来挂载安装本仓库）。
- **记忆分工边界**：

| 层 | 载体 | 记什么 | 是否进 Git | 负责仓库 |
|---|---|---|---|---|
| **Project Memory** | `<项目>/project-memory/` | 跨 skill 通用的项目架构选型、业务口径、历史结论、全局偏好 | 随项目提交（可团队共享） | **本仓库 (`memory-manager`)** |
| **Skill Memory** | `<skill>/skill-memory.md` | 单个 skill 的本机路径、路由表、个人偏好、**skill × 项目执行经验**与 vendor 版本 | `.gitignore` 忽略（仅留本机） | [**`DeepVite/skill-manager`**](https://github.com/DeepVite/skill-manager) |

两层各司其职：跨 skill 的项目知识沉淀进 `project-memory/`，单个 skill 自己的本机环境、个人偏好与项目执行经验沉淀进 `<skill>/skill-memory.md`，互不污染。

## License

[Apache-2.0](LICENSE)
