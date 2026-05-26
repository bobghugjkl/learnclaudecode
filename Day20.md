# Day 21 — s20 Comprehensive Agent 完整学习笔记

> 学习日期：2026-05-26
> 项目：shareAI-lab/learn-claude-code
> 本节文件：`s20_comprehensive/code.py`（2069行）

---

## 一、今天学了什么

**核心主题：机制很多，循环一个。**

s01-s19 每章加一个机制，s20 把它们全部合回同一个 while True 循环。没有新机制，只是把所有东西归位。

本质上就是手写了一个 LangChain/LangGraph 框架——只不过因为多 Agent 协作太底层，用现成框架很难控制，所以从零实现。

---

## 二、整体架构

```
用户输入
    ↓
UserPromptSubmit hooks（s04）
    ↓
注入 cron 触发的消息（s14）
注入后台任务完成通知（s13）
每3轮提醒更新 todo
    ↓
Context Compact 压缩管线（s08）
tool_result_budget → snip_compact → micro_compact → compact_history
    ↓
组装 System Prompt（s10）
身份 + 工具 + workspace + skills目录 + memory + MCP状态
    ↓
【LLM 调用】（s11 错误恢复包裹）
    ↓
有 tool_use block？
  否 → Stop hooks → 返回
  是 ↓
PreToolUse hooks + 权限检查（s03/s04）
    ↓
工具分发（s02）
  内置工具 / MCP工具（s19）/ 后台dispatch（s13）
    ↓
PostToolUse hooks（s04）
    ↓
tool_result 追加 messages → 回到循环顶部
```

---

## 三、代码从头到尾每个函数讲解

### 全局常量

```python
DEFAULT_MAX_TOKENS = 8000     # 默认token上限
ESCALATED_MAX_TOKENS = 16000  # max_tokens触发后升级到这个
MAX_RETRIES = 3               # 最多重试3次（429/529）
MAX_CONSECUTIVE_529 = 2       # 连续2次529就切换备用模型
CONTEXT_LIMIT = 50000         # 上下文超过这个就压缩
KEEP_RECENT_TOOL_RESULTS = 3  # micro_compact保留最近3个tool_result
PERSIST_THRESHOLD = 30000     # 超过这个字节的工具输出写到磁盘
```

---

### terminal_print(text)

**干什么：** 安全打印，避免在用户输入时破坏终端显示。

```python
def terminal_print(text: str):
    if threading.current_thread() is threading.main_thread() or not CLI_ACTIVE:
        print(text)
        return
    # 后台线程打印：先清除当前行，打印内容，再恢复输入提示符
    print(f"\r\033[K{text}")
    print(PROMPT + line, end="", flush=True)
```

用处：cron 线程、后台任务线程在主线程等待用户输入时，也能干净地打印日志。

---

### Task System（s12）

#### `Task` dataclass

```python
@dataclass
class Task:
    id: str           # "task_1779763887_4805"
    subject: str      # "setup database"
    description: str
    status: str       # pending | in_progress | completed
    owner: str | None # 认领者
    blockedBy: list[str]  # 依赖的任务ID列表
    worktree: str | None  # s18新增：绑定的worktree名
```

#### `create_task(subject, description, blockedBy)`

创建任务，生成唯一ID（时间戳+随机数），status默认pending，立刻写磁盘。

#### `save_task(task)` / `load_task(task_id)`

保存：把Task对象转成JSON写到 `.tasks/{id}.json`。
读取：从文件读JSON，转回Task对象。

#### `can_start(task_id)`

检查任务的所有依赖（blockedBy）是否都completed。文件不存在也视为阻塞。

#### `claim_task(task_id, owner)`

认领任务：检查status必须是pending、没有owner、所有依赖完成，才能认领。成功后status→in_progress，写磁盘。

#### `complete_task(task_id)`

完成任务：status→completed，扫描所有任务找出刚刚被解锁的下游任务，告知Agent。

---

### Worktree System（s18）

#### `validate_worktree_name(name)`

校验名字只允许字母数字和 `._-`，防止路径穿越攻击（`../../../etc`）。

#### `run_git(args)`

执行git命令，返回`(成功/失败, 输出内容)`。统一入口，方便处理超时和错误。

#### `log_event(event_type, worktree_name, task_id)`

把每次worktree操作（create/remove/keep）追加写到 `.worktrees/events.jsonl`，方便审计。

#### `create_worktree(name, task_id)`

1. 校验名字
2. 执行 `git worktree add .worktrees/{name} -b wt/{name} HEAD`
3. 如果传了task_id，调 `bind_task_to_worktree` 绑定
4. 写事件日志

#### `bind_task_to_worktree(task_id, worktree_name)`

只做一件事：把任务的worktree字段设置为worktree名字，写磁盘。不改任务状态。

#### `_count_worktree_changes(path)`

检查worktree里有多少未commit的文件改动和未push的commit，用于remove前的安全检查。

#### `remove_worktree(name, discard_changes=False)`

删除worktree：先检查名字合法、目录存在；默认有改动时拒绝删除（防止误删）；成功后删目录、删分支、写日志。

#### `keep_worktree(name)`

不删，只写一条"keep"日志，留着分支等人工review后合并。

---

### Skill Loading（s07）

#### `_parse_frontmatter(text)`

解析Markdown文件开头的YAML元数据（`---`包裹的部分），提取name、description等字段。

#### `scan_skills()`

扫描 `skills/` 目录，把每个有 `SKILL.md` 的子目录注册到 `SKILL_REGISTRY` 字典。启动时自动调用一次。

#### `list_skills()`

返回所有技能的名字和描述，用于放在system prompt里让LLM知道有哪些技能可以load。

#### `load_skill(name)`

按名字从SKILL_REGISTRY里取技能的完整内容，返回给LLM。技能内容只在需要时才加载（按需加载，不撑爆context）。

---

### Prompt Assembly（s10）

#### `assemble_system_prompt(context)`

每轮重新组装system prompt，包含：
- 身份（"你是一个coding agent"）
- 工具列表说明
- 工作目录
- 当前时间
- Skills目录（只放目录，完整内容用load_skill按需加载）
- 记忆内容（如果有）
- 已连接的MCP server名字

---

### Basic Tools

#### `safe_path(p, cwd=None)`

把相对路径转成绝对路径，检查不能跑出工作目录（防路径穿越）。支持传cwd参数，队友在worktree里时用worktree路径。

#### `run_bash(command, cwd=None, run_in_background=False)`

执行shell命令，超时120秒，输出截断到50000字符。cwd参数支持在worktree里执行。

#### `run_read(path, limit, offset, cwd=None)`

读文件，支持偏移量和行数限制，支持worktree cwd。

#### `run_write(path, content, cwd=None)`

写文件，自动创建父目录，支持worktree cwd。

#### `run_edit(path, old_text, new_text, cwd=None)`

精确替换文件中的一段文字（只替换第一次出现），找不到就报错。比write_file更安全，不会覆盖整个文件。

#### `run_glob(pattern, cwd=None)`

用glob模式找文件，比如 `"**/*.py"` 找所有Python文件。

---

### MessageBus（s15）

#### `MessageBus.send(from_agent, to_agent, content, msg_type, metadata)`

往 `.mailboxes/{to_agent}.jsonl` 追加一行JSON消息。发消息就是写文件。

#### `MessageBus.read_inbox(agent)`

读 `.mailboxes/{agent}.jsonl` 的所有消息，读完删除文件（消费式，防重复处理）。

---

### Protocol State（s16）

#### `ProtocolState` dataclass

记录一个协议请求的状态：谁发给谁、类型（shutdown/plan_approval）、状态（pending/approved/rejected）。

#### `new_request_id()`

生成唯一请求ID，格式 `req_xxxxxx`（6位随机数）。

#### `match_response(response_type, request_id, approve)`

收到回复后，通过request_id找到对应的请求，校验类型匹配，更新status。防止重复处理、防止类型混淆。

#### `consume_lead_inbox(route_protocol=True)`

读Lead的收件箱，自动路由协议回复消息（`_response`结尾的）到`match_response`更新状态，返回所有消息给调用方。

---

### Autonomous Agent（s17）

#### `scan_unclaimed_tasks()`

扫描所有任务，找出status=pending、没有owner、所有依赖完成的任务。队友idle时自动认领这些任务。

#### `idle_poll(agent_name, messages, name, role, worktree_context)`

队友做完任务后进入idle阶段，每5秒检查一次：
1. 先检查收件箱（优先处理shutdown_request）
2. 再扫任务看板，有任务就认领
3. 60秒没有新任务就返回"timeout"

返回值：`"work"` / `"shutdown"` / `"timeout"`

---

### Teammate Thread（s15-s17综合）

#### `spawn_teammate_thread(name, role, prompt)`

创建一个队友线程，内部包含：

**`wt_ctx`**：队友自己的工作目录记录，认领带worktree的任务后自动切换。

**`handle_inbox_message(name, msg, messages)`**：处理收件箱里的协议消息：
- `shutdown_request` → 回复shutdown_response，返回True（停止）
- `plan_approval_response` → 注入审批结果到messages，返回False（继续）

**`_run_bash/read/write`**：包装基础工具，传入`_wt_cwd()`，让操作在正确目录下执行。

**`_run_claim_task(task_id)`**：认领任务后读取task.worktree字段，自动设置wt_ctx。

**`run()` 主循环**：
```
while True:
    WORK阶段（最多10轮LLM调用）
        每轮：检查inbox → 处理协议 → 调LLM → 执行工具
        submit_plan后停下等审批
    IDLE阶段（最多60秒）
        idle_poll：检查inbox → 扫任务看板
        找到任务 → 回到WORK
        收到shutdown/timeout → 退出
完成后发summary给Lead
```

---

### `_teammate_submit_plan(from_name, plan)`

队友调用submit_plan工具时触发：
1. 创建ProtocolState记录，type=plan_approval，status=pending
2. 发plan_approval_request给Lead收件箱
3. 返回request_id，队友停下等Lead审批

---

### Lead Protocol Tools

#### `run_request_shutdown(teammate)`

给队友发shutdown_request，附带request_id，创建ProtocolState追踪状态。

#### `run_request_plan(teammate, task)`

给队友发普通消息，让它提交计划。

#### `run_review_plan(request_id, approve, feedback)`

Lead审批队友的计划：更新ProtocolState状态，给队友发plan_approval_response。

---

### Hooks + Permission（s03/s04）

#### `HOOKS` 字典

```python
HOOKS = {"UserPromptSubmit": [], "PreToolUse": [], "PostToolUse": [], "Stop": []}
```

四个hook点，每个可以挂多个callback函数。

#### `register_hook(event, callback)`

往某个hook点注册回调函数。

#### `trigger_hooks(event, *args)`

触发某个hook点的所有回调，第一个返回非None值就停止（用于权限拦截）。

#### `permission_hook(block)`

PreToolUse hook的实现：
- bash命令：检查DENY_LIST（直接拒绝），检查DESTRUCTIVE（询问用户）
- MCP工具：标注(destructive)的询问用户
- 返回None表示允许，返回字符串表示拒绝（内容作为错误消息）

---

### Subagent（s06）

#### `spawn_subagent(description)`

一次性子Agent：独立的messages、独立的LLM调用，只返回最终摘要，中间过程丢弃。解决"上下文隔离"问题。

---

### Context Compaction（s08）

#### `estimate_size(messages)`

估算messages的大小（JSON序列化后的字节数）。

#### `tool_result_budget(messages, max_bytes=200000)`

检查最新一条user消息里的tool_result，总大小超过200KB时，把最大的几个压缩（写到磁盘，只保留预览）。

#### `snip_compact(messages, max_messages=50)`

消息超过50条时，保留头3条+尾47条，中间用 `[snipped N messages]` 替代。

#### `micro_compact(messages)`

保留最近3个tool_result，更早的替换成 `[Earlier tool result compacted. Re-run if needed.]`。

#### `summarize_history(messages)`

调LLM对整个对话历史生成摘要，保留目标、关键发现、已改文件、剩余工作。

#### `compact_history(messages)`

重量级压缩：先保存transcript到磁盘，再调summarize_history，用摘要替换整个历史。

#### `reactive_compact(messages)`

应急压缩（prompt_too_long时触发）：保存transcript，生成摘要，保留最后5条消息，返回压缩后的messages。

---

### Error Recovery（s11）

#### `RecoveryState`

追踪恢复状态：是否升级过max_tokens、续写次数、连续529次数、是否压缩过、当前使用的模型。

#### `retry_delay(attempt)`

指数退避公式：`min(500 × 2^attempt, 32000) / 1000 + 随机抖动(0~25%)`。

#### `with_retry(fn, state)`

包裹LLM调用，处理429（指数退避重试）和529（指数退避+连续2次切换备用模型）。其他异常直接抛出。

#### `is_prompt_too_long_error(e)`

检查异常是不是"prompt太长"类型（检查多个关键词，兼容不同API格式）。

---

### Background Tasks（s13）

#### `is_slow_operation(tool_name, tool_input)`

启发式判断：bash命令包含install/build/test等关键词认为是慢操作。

#### `should_run_background(tool_name, tool_input)`

判断是否走后台：模型显式传`run_in_background=True`，或启发式判断是慢操作。

#### `start_background_task(block, handlers)`

创建daemon线程执行工具，立刻返回bg_id（不等命令跑完）。结果存到`background_results`字典。

#### `collect_background_results()`

收集已完成的后台任务，格式化成`<task_notification>` XML，返回给agent_loop注入到messages。

---

### Cron Scheduler（s14）

#### `CronJob` dataclass

记录一个定时任务：cron表达式、触发时注入的prompt、是否周期性、是否持久化。

#### `_cron_field_matches(field, value)`

匹配单个cron字段：支持 `*`、`*/N`、`N-M`、`N,M,...`、具体数字。

#### `cron_matches(cron_expr, dt)`

匹配完整5字段cron表达式，日和星期同时约束时用OR语义（Unix标准）。

#### `validate_cron(cron_expr)`

校验cron表达式格式，返回错误信息或None（合法）。

#### `save_durable_jobs()` / `load_durable_jobs()`

持久化durable任务到 `.scheduled_tasks.json`，重启后恢复。

#### `schedule_job(cron, prompt, recurring, durable)`

注册定时任务：先校验表达式，再写内存和磁盘。

#### `cron_scheduler_loop()`

daemon线程，每秒检查一次：时间匹配 + 这分钟没触发过 → 把任务加入cron_queue。用`_last_fired`防止同一分钟重复触发。

---

### MCP Plugin（s19）

#### `MCPClient`

模拟MCP客户端：存工具描述（发给LLM看）和执行函数（Agent调用时用）。

#### `normalize_mcp_name(name)`

把非字母数字字符替换成`_`，保证工具名安全。

#### `connect_mcp(name)`

连接MCP server：调factory创建MCPClient，注册到`mcp_clients`字典，返回发现的工具列表。

#### `assemble_tool_pool()`

把内置工具和所有已连接MCP server的工具合并，MCP工具名加 `mcp__{server}__{tool}` 前缀防冲突。

---

### Agent Loop（核心）

#### `prepare_context(messages)`

LLM调用前的压缩管线：
```
tool_result_budget → snip_compact → micro_compact → （超限）compact_history
```

#### `build_user_content(results)`

把后台任务通知和工具结果合并成一条user消息内容。

#### `inject_background_notifications(messages)`

把已完成的后台任务通知注入到messages（作为单独一条user消息）。

#### `call_llm(messages, context, tools, state, max_tokens)`

组装system prompt，调`with_retry`包裹的LLM请求。

#### `agent_loop(messages, context)` ← 最核心

```python
while True:
    # 1. 注入cron触发的任务
    fired = consume_cron_queue()
    for job in fired:
        messages.append({"role": "user", "content": f"[Scheduled] {job.prompt}"})

    # 2. 注入后台任务完成通知
    inject_background_notifications(messages)

    # 3. 每3轮提醒更新todo
    if rounds_since_todo >= 3:
        messages.append({"role": "user", "content": "<reminder>Update your todos.</reminder>"})

    # 4. 压缩上下文
    prepare_context(messages)

    # 5. 重建工具池（MCP可能有变化）
    tools, handlers = assemble_tool_pool()

    # 6. 调LLM（错误恢复包裹）
    try:
        response = call_llm(messages, context, tools, state, max_tokens)
    except prompt_too_long:
        reactive_compact → continue
    except other:
        return

    # 7. max_tokens处理
    if response.stop_reason == "max_tokens":
        if not has_escalated: 升级token → continue
        else: 注入续写提示 → continue（最多2次）

    # 8. 正常完成
    messages.append(assistant消息)
    if not has_tool_use: Stop hooks → return

    # 9. 工具执行
    for block in tool_use_blocks:
        if block.name == "compact": 立刻压缩 → break
        blocked = PreToolUse hooks  # 权限检查
        if blocked: 返回拒绝结果 → continue
        if should_run_background: 后台执行 → continue
        output = 执行工具
        PostToolUse hooks
        追加tool_result

    # 10. 把结果（+后台通知）追加回messages
    messages.append(user消息with tool_results)
```

#### `cron_autorun_loop(history, context)`

daemon线程，每秒检查cron_queue，有任务就自动注入并跑一轮agent_loop。这样即使用户没有输入，定时任务也能自动执行。

#### `__main__` 入口

```python
CLI_ACTIVE = True
# 启动cron自动运行线程
threading.Thread(target=cron_autorun_loop, ..., daemon=True).start()

while True:
    query = input(PROMPT)
    trigger_hooks("UserPromptSubmit", query)  # UserPromptSubmit hook
    history.append(user消息)
    with agent_lock:                           # 防止cron线程同时运行
        agent_loop(history, context)
    # 处理Lead收件箱（队友消息）
    inbox = consume_lead_inbox(route_protocol=True)
    if inbox: history.append(inbox消息)
```

`agent_lock` 保证 cron 自动运行和用户输入不会同时跑 agent_loop，互相冲突。

---

## 四、所有机制在循环中的位置

| 位置 | 机制 | 来自 |
|------|------|------|
| 用户输入后 | UserPromptSubmit hook | s04 |
| 循环顶部 | cron队列注入 | s14 |
| 循环顶部 | 后台任务通知注入 | s13 |
| 循环顶部 | todo提醒 | s05 |
| LLM前 | 4层压缩管线 | s08 |
| LLM前 | system prompt组装 | s10 |
| LLM前 | 工具池组装（含MCP） | s02/s19 |
| LLM调用 | 错误恢复 | s11 |
| 工具执行前 | PreToolUse hook + 权限 | s03/s04 |
| 工具分发 | dispatch map | s02 |
| 工具执行时 | 后台dispatch | s13 |
| 工具执行后 | PostToolUse hook | s04 |
| 没有tool_use时 | Stop hook | s04 |
| 循环外 | 队友线程 | s15-s17 |
| 循环外 | cron调度线程 | s14 |

---

## 五、27个内置工具一览

| 工具 | 来自 | 作用 |
|------|------|------|
| bash | s01 | 执行shell命令 |
| read_file | s02 | 读文件 |
| write_file | s02 | 写文件 |
| edit_file | s20新增 | 精确替换文件中一段文字 |
| glob | s20新增 | 按模式找文件 |
| todo_write | s05 | 管理当前会话todo列表 |
| task | s06 | 启动一次性子Agent |
| load_skill | s07 | 按需加载技能内容 |
| compact | s08 | 主动触发压缩 |
| create_task | s12 | 创建持久化任务 |
| list_tasks | s12 | 列出所有任务 |
| get_task | s12 | 查看任务详情 |
| claim_task | s12 | 认领任务 |
| complete_task | s12 | 完成任务 |
| schedule_cron | s14 | 注册定时任务 |
| list_crons | s14 | 列出定时任务 |
| cancel_cron | s14 | 取消定时任务 |
| spawn_teammate | s15 | 启动队友线程 |
| send_message | s15 | 给队友发消息 |
| check_inbox | s15 | 查看收件箱 |
| request_shutdown | s16 | 请求队友关机 |
| request_plan | s16 | 让队友提交计划 |
| review_plan | s16 | 审批队友的计划 |
| create_worktree | s18 | 创建独立工作目录 |
| remove_worktree | s18 | 删除工作目录 |
| keep_worktree | s18 | 保留工作目录等review |
| connect_mcp | s19 | 连接MCP外部服务 |

---

## 六、实际运行结果

```
[cron auto] Run the "date" command    ← s14 durable cron自动触发
s20 >> Create a todo list...
> bash
[HOOK] bash                           ← PreToolUse hook触发
[HOOK] UserPromptSubmit: E:\...       ← UserPromptSubmit hook触发
[cron inject] Run the "date" command  ← cron消息注入到对话
```

所有机制同时工作，互不干扰。

---

## 七、面试题

**Q1：为什么要用 `agent_lock` 保护 agent_loop？**

cron 自动运行线程和主线程都会调用 agent_loop，如果同时运行会导致 messages 列表被同时修改，history 混乱。`agent_lock` 保证同一时刻只有一个线程在跑 agent_loop。

**Q2：为什么压缩管线要分4层，而不是直接调 compact_history？**

`compact_history` 要调LLM生成摘要，很慢也很贵。能用轻量手段解决就不用LLM：先裁大输出（tool_result_budget）、再裁消息数量（snip_compact）、再压缩旧工具结果（micro_compact），只有还是太大才用LLM压缩（compact_history）。

**Q3：todo_write 和 Task System 同时存在，有什么区别？**

todo_write 是会话内的轻量计划，存在内存/简单文件里，帮助单个Agent不漂移、不忘记当前目标。Task System 是跨会话的持久化任务图，支持依赖关系和多Agent认领。两者解决不同粒度的问题，可以同时使用。

**Q4：s20 的 `has_tool_use` 函数判断的是什么，而不是直接用 stop_reason？**

stop_reason 是API返回的，但实际内容里的 tool_use block 才是真相。README说"CC源码也不直接信任 stop_reason"——有时 stop_reason 是 end_turn 但content里仍有 tool_use block，以实际block为准更可靠。

---

## 八、最后的话

从 s01 到 s20，代码表面越来越复杂，但核心始终没变：

```python
while True:
    response = LLM(messages, tools)
    if not has_tool_use(response.content):
        return
    results = execute_tools(response.content)
    messages.append(tool_results)
```

**机制很多，循环一个。**

这门课教的不只是代码，而是理解"为什么一个能长期工作的Agent需要这些机制"——每个机制都在解决一个真实的工程问题：上下文会满、API会限流、任务有依赖、多人会冲突、工具需要隔离。

下一步：把这个 Harness 和 YOLOv8 制动片检测项目结合，做成完整的制动片检测 Agent Harness，写进简历。