# Day 18 — s17 Autonomous Agents 完整学习笔记

> 学习日期：2026-05-26
> 项目：shareAI-lab/learn-claude-code
> 本节文件：`s17_autonomous_agents/code.py`

---

## 一、今天学了什么

**核心主题：队友自组织——不需要 Lead 手动分配任务，队友自己去任务看板认领，做完再找下一个。**

s16 的问题：任务看板上10个任务，Lead 要手动 assign 10次，不能扩展。s17 的解决方案：去中心化，任务放在看板上，队友空闲了自己去抢。

---

## 二、今天遇到的问题和理解过程

### 问题1：为什么不加一个中央分配者

**思路：** 加一个 supervisor 自动分配不行吗？

**引导后的理解：** 中央分配者会成为瓶颈，它挂了所有人都停了。s17 选择去中心化——任务放在 `.tasks/` 目录，谁空闲了谁去抢，就像超市收银台顾客自己选队排，不需要专人分配。

### 问题2：第一次任务从哪来

**疑问：** IDLE 是做完任务后才去看板，第一次做什么？

**引导后的理解：** `spawn_teammate` 的 `prompt` 参数就是第一条消息，直接告诉队友"去看板找任务"。第一次靠 `prompt`，后续靠 `idle_poll`。

### 问题3：`return "work"` 为什么在 for 循环外面

```python
if inbox:
    for msg in inbox:
        if msg.get("type") == "shutdown_request":
            return "shutdown"   # 在 for 里
    return "work"               # 在 for 外，if 里
```

**理解：** 先把所有消息扫完，确认没有 shutdown_request，才返回 "work"。如果放在 for 里，第一条不是 shutdown_request 就立刻返回，后面的消息没扫到，可能漏掉 shutdown_request。

---

## 三、队友生命周期：三阶段

**s16：**
```
WORK → 退出
```

**s17：**
```
WORK（最多10轮LLM调用）
  ↓ LLM不再调工具
IDLE（每5秒扫一眼，最多60秒）
  ↓ 找到任务 → 回到WORK
  ↓ 收到shutdown → SHUTDOWN
  ↓ 60秒没任务 → SHUTDOWN
SHUTDOWN（发summary给Lead）
```

---

## 四、idle_poll 详解

```python
IDLE_POLL_INTERVAL = 5   # 每5秒检查一次
IDLE_TIMEOUT = 60         # 最多等60秒

def idle_poll(agent_name, messages, name, role) -> str:
    for _ in range(IDLE_TIMEOUT // IDLE_POLL_INTERVAL):  # 循环12次
        time.sleep(IDLE_POLL_INTERVAL)  # 等5秒

        # ① 优先检查收件箱
        inbox = BUS.read_inbox(agent_name)
        if inbox:
            for msg in inbox:
                if msg.get("type") == "shutdown_request":
                    # 回复shutdown_response，立刻退出
                    return "shutdown"
            # 扫完没有shutdown_request，注入普通消息
            messages.append({"role": "user",
                "content": "<inbox>" + json.dumps(inbox) + "</inbox>"})
            return "work"

        # ② 扫任务看板
        unclaimed = scan_unclaimed_tasks()
        if unclaimed:
            task = unclaimed[0]
            result = claim_task(task["id"], agent_name)
            if "Claimed" in result:  # 检查是否抢到了
                messages.append({"role": "user",
                    "content": f"<auto-claimed>Task {task['id']}: "
                               f"{task['subject']}</auto-claimed>"})
                return "work"

    return "timeout"  # 60秒没有新任务
```

**返回值含义：**
- `"work"` → 找到任务或收到新消息，回到 WORK 阶段
- `"shutdown"` → 收到关机请求，退出
- `"timeout"` → 60秒没有新任务，退出

**为什么收件箱优先于任务看板？**
收件箱可能有 shutdown_request，需要立刻响应。如果先扫任务看板，可能耽误关机响应。

**为什么检查 `"Claimed" in result`？**
两个队友可能同时发现同一个任务，都去 claim，但只有一个能成功。失败的那个继续等下一轮轮询，不能把失败当成功处理。

---

## 五、scan_unclaimed_tasks 详解

```python
def scan_unclaimed_tasks() -> list[dict]:
    unclaimed = []
    for f in sorted(TASKS_DIR.glob("task_*.json")):
        task = json.loads(f.read_text())
        if (task.get("status") == "pending"      # 必须是pending
                and not task.get("owner")         # 没有人认领
                and can_start(task["id"])):        # 依赖全部完成
            unclaimed.append(task)
    return unclaimed
```

三个条件缺一不可：
1. `status == "pending"` → 没有在进行中或已完成
2. `not owner` → 没有人认领
3. `can_start` → 所有 blockedBy 依赖已完成（s12 学过的函数）

---

## 六、外层 while True 主循环

```python
while True:
    # 身份重注入（压缩后恢复）
    if len(messages) <= 3:
        messages.insert(0, {"role": "user",
            "content": f"<identity>You are '{name}', role: {role}...</identity>"})

    # WORK 阶段（最多10轮）
    should_shutdown = False
    for _ in range(10):
        inbox = BUS.read_inbox(name)
        for msg in inbox:
            stopped = handle_inbox_message(name, msg, messages)
            if stopped:
                should_shutdown = True
                break
        if should_shutdown:
            break
        # LLM调用 + 工具执行
        if response.stop_reason != "tool_use":
            break  # WORK结束

    if should_shutdown:
        break  # 跳出while True

    # IDLE 阶段
    idle_result = idle_poll(name, messages, name, role)
    if idle_result in ("shutdown", "timeout"):
        break  # 跳出while True
    # idle_result == "work" → 继续while True，回到WORK
```

**关键设计：**
- 外层 `while True` 控制 WORK/IDLE 交替
- 内层 `for 10` 控制 WORK 最多10轮
- `idle_poll` 返回 `"work"` 才继续外层循环，其他都退出

---

## 七、身份重注入

```python
if len(messages) <= 3:
    messages.insert(0, {"role": "user",
        "content": f"<identity>You are '{name}', role: {role}. "
                   f"Continue your work.</identity>"})
```

`messages` 太短说明发生了 Context Compact（s08）——对话历史被压缩掉了，队友可能忘记自己是谁。重新在最前面插入身份消息。

---

## 八、实际运行结果分析

```
[create] setup database
[create] write API
[create] write tests (blockedBy: task_..._9350)
[teammate] alice spawned
[teammate] bob spawned

[bus] alice → lead: (shutdown_response) ...   ← alice 处理了上次遗留的关机请求
[protocol] alice approved shutdown (req_342381)

[claim] setup database → in_progress          ← 自动认领
[claim] write API → in_progress               ← 自动认领
[idle] bob auto-claimed: write API            ← bob 在IDLE阶段认领了任务
[idle] bob timeout (60s)                      ← 60秒没新任务，退出
```

**观察到的现象：**
1. alice 处理了 s16 遗留的 shutdown_request——MessageBus 文件持久化的副作用
2. bob 在 IDLE 阶段自动认领了 write API，没有 Lead 分配
3. write tests 没有被认领——因为依赖 write API 没有 complete
4. bob 60秒超时自动 SHUTDOWN

---

## 九、Harness vs LangChain/LangGraph

今天也讨论了这个问题：

| | Harness（本课程） | LangChain/LangGraph |
|---|---|---|
| 方式 | 从零手写框架 | 用封装好的组件 |
| 理解深度 | 知道每一行在做什么 | 不一定知道底层 |
| 开发速度 | 慢 | 快 |
| 面试价值 | 高（展示底层理解） | 中（会用但不懂原理） |

LangChain 底层做的事情，就是这门课手写的东西。学完 Harness 再用 LangChain，能看懂它在做什么，遇到 bug 知道从哪找原因。两个都会比只会 LangChain 有优势。

---

## 十、知识串联

| 机制 | 来自 | s17 的体现 |
|------|------|-----------|
| can_start 依赖检查 | s12 Task System | scan_unclaimed_tasks 用它过滤可认领任务 |
| claim_task | s12 Task System | 队友自动认领时调用 |
| daemon 线程 | s13 | 每个队友跑在 daemon 线程里 |
| MessageBus 收件箱 | s15 | idle_poll 每5秒检查收件箱 |
| shutdown 握手 | s16 | IDLE 阶段也能响应 shutdown_request |
| Context Compact | s08 | messages 太短触发身份重注入 |

---

## 十一、相对 s16 的变更

| 组件 | s16 | s17 |
|------|-----|-----|
| 任务分配 | Lead 手动 assign | 队友自动认领 |
| 队友生命周期 | WORK → 退出 | WORK → IDLE → SHUTDOWN |
| IDLE 超时 | 无 | 60秒 |
| 新函数 | — | idle_poll, scan_unclaimed_tasks |
| 队友工具 | 5个 | 8个（+list_tasks, claim_task, complete_task） |
| 身份保持 | 仅system prompt | 压缩后自动重注入 |

---

## 十二、面试题

**Q1：为什么用去中心化任务认领，而不是加一个中央分配者？**

中央分配者是单点故障，它挂了所有队友都停了，也是性能瓶颈。去中心化让每个队友自己扫看板认领，天然并行，任何一个队友挂了不影响其他人。

**Q2：两个队友同时发现同一个任务怎么办？**

两个都会调 `claim_task`，但 `claim_task` 里检查 `task.owner`——第一个认领成功后设置了 owner，第二个来的时候发现 owner 不为空，返回失败。失败的队友检查 `"Claimed" in result`，发现没抢到，继续等下一轮轮询找别的任务。真实 CC 用文件锁保证原子性。

**Q3：身份重注入为什么用 `messages.insert(0, ...)` 而不是 `append`？**

身份信息需要放在最前面，作为上下文的起点。`append` 放在末尾，LLM 可能会把它当成最新的用户指令而不是背景信息。`insert(0, ...)` 放在最前面，作为整个对话的基础。

**Q4：write tests 为什么没有被认领？**

`scan_unclaimed_tasks` 里调用了 `can_start` 检查依赖。write tests 的 `blockedBy = [write API 的 task_id]`，而 write API 虽然被 bob 认领了（in_progress），但没有被标记为 completed。`can_start` 要求所有依赖都是 completed 才返回 True，所以 write tests 一直处于被阻塞状态，不会出现在可认领列表里。

---

## 十三、下一步：Day 19 — s18 Worktree Isolation

队友自组织了，但 alice 和 bob 都在同一个目录下工作——alice 改 `config.py`，bob 也改 `config.py`，互相覆盖。

s18 Worktree Isolation → 每个任务有自己独立的工作目录，互不干扰。