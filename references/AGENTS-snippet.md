# lite-text-memory 硬规则片段（强制层）· 三模式

**安装方法**：把「模式块」（ON / LAZY / OFF 三选一，新项目默认贴 ON）整段粘贴到项目指令文件的**最顶部**。ZCode / Codex CLI / Cursor → `AGENTS.md`；Claude Code → `CLAUDE.md`（内容相同）。

**为什么必须有它**：skill 只能接住「写路径」；召回发生在话题与记忆无关的时刻，只有常驻指令文件里的硬规则能保证索引被读。只装 skill 不贴 snippet = 召回静默失联。

**切换模式**：对话里说「关闭记忆系统 / 记忆改成有需要再读 / 开启记忆系统」，模型用本文件里目标模式块的整段文本替换指令文件中现有块。**本文件是三块文本的唯一源**（防漂移），切换动作详见 MANUAL.md §10。

---

## 模式块文本（三选一）

### ON · 每次对话读取（默认）

```markdown
<!-- lite-text-memory v0.5.0 | 模式:ON | 置顶无例外 | 可说「本次对话不开启记忆」单次静音；说「关闭/调整记忆系统」切换模式块 -->

## 持久记忆（lite-text-memory）— 无例外

1. 每次会话开始，先 Read `project-memory/MEMORY.md`（记忆索引与导航规则），据此判断是否有与本任务相关的记忆需要读全文；文件不存在视为尚无记忆，继续任务。
2. 需要时顺着索引与记忆正文中的 `[[slug]]` 链接按需 Read 记忆全文。记忆只保证「写入当时为真」：引用其中提到的文件、配置、结论之前，先验证现在仍然成立。
3. 新建/删除/合并/改名记忆：先装载 memory-manager skill（无 skill 机制的环境改为 Read `project-memory/MANUAL.md`）再动手；小幅原地更新可直接 Edit 记忆文件+索引行，免装载。写完必须**同一回合**更新索引行。
4. 用户宣布「本次对话不开启记忆」或同义表述时：本会话不读、不写记忆；不改本块，下次会话自动恢复。
5. 读索引时顺带看顶部 `ltm-state`：按 memory-manager §9 判断「多了就整理 / 久了就体检」，命中就一句话问并给三档；用户拒绝则把 `snooze` 写成今天+7 天，期间不再提。
6. 关键信息**当回合主动写入**（触发清单见各库 MEMORY.md 头部第④行），不得等用户说「记住」；任务收尾自查有无漏写，有则补写；拿不准要不要记就问一句。
```

### LAZY · 有需要时读取

```markdown
<!-- lite-text-memory v0.5.0 | 模式:LAZY | 按需读取 | 其余口径同 ON -->

## 持久记忆（lite-text-memory）— 按需模式

1. 仅当任务明显涉及既往记忆（用户提及偏好、既往决策、之前结论）或需要写入记忆时，才 Read `project-memory/MEMORY.md`；日常任务不主动读。
2. 新建/删除/合并/改名记忆：先装载 memory-manager skill（或 Read `project-memory/MANUAL.md`），先查重再写，写完**同一回合**更新索引行；小幅原地更新可直接 Edit 记忆文件+索引行，免装载。
3. 用户宣布「本次对话不开启记忆」时：本会话不读、不写；不改本块。
4. 读到 `ltm-state` 时按 memory-manager §9 判断：多了就整理、久了就体检；命中一句话问，拒绝则 `snooze` = 今天+7 天。
5. 关键信息**当回合主动写入**（触发清单见各库 MEMORY.md 头部第④行），不得等用户说「记住」；任务收尾自查有无漏写，有则补写；拿不准就问一句。
```

### OFF · 不读取（数据保留）

```markdown
<!-- lite-text-memory v0.5.0 | 模式:OFF | 记忆系统已停用，数据保留于 project-memory/；「开启记忆系统」恢复 -->

记忆系统（lite-text-memory）已关闭：本会话不读取、不写入任何记忆文件。
数据仍在 `project-memory/`。说「开启记忆系统」经 memory-manager skill 恢复为 ON。
```

---

## 附注

- **无 skill 机制的环境**：把 skill 的 `references/MANUAL.md` 拷贝为项目 `project-memory/MANUAL.md`（ON/LAZY 块第 3 条已预写 fallback 路径）；切模式时手动整块替换文本。
- **双保险升级**：harness 支持 session-start hook 时，可加一条 hook 在会话启动时把 `project-memory/MEMORY.md` 内容注入上下文（被动注入）；snippet 保底、hook 增强，两者并存不冲突（OFF 期间应同步停用 hook）。
- **团队仓库注意**：AGENTS.md 随 git 提交，切到 OFF / LAZY 影响所有协作者。个人临时停用一律说「本次对话不开启记忆」（会话级静音，不落盘），不要改共享文件。
- **优先级**：用户当场明确指示 > 会话静音 > 模式标记。
