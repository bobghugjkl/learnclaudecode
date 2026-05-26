# Day 17 — s16 Team Protocols 完整学习笔记

> 学习日期：2026-05-25
> 项目：shareAI-lab/learn-claude-code
> 本节文件：`s16_team_protocols/code.py`

---

## 一、今天学了什么

**核心主题：队友之间的结构化握手协议——request → response，通过 request_id 关联，有状态机追踪。**

s15 的通信是松散的，发消息没有结构，没法知道回复对应哪个请求。s16 引入两个协议：关机握手和计划审批。两者结构完全一样，一套机制搞定。

---

## 二、今天遇到的问题和理解过程

### 问题1：为什么需要 ProtocolState，光靠消息本身不够吗

**引导后的理解：**

Lead 同时给 alice 和 bob 发了关机请求，alice 和 bob 都回复了"好的关了"。没有 `request_id` 的话，Lead 不知道哪个回复对应哪个请求。

`ProtocolState` 给每个需要等回复的请求分配唯一 ID，回复带着同一个 ID 回来，Lead 就能精确匹配。

普通消息不需要等回复，直接发就行。协议消息需要等回复，所以要追踪状态。

### 问题2：为什么关机需要握手，直接杀线程不行吗

**引导后的理解：**

直接杀线程会打断 alice 正在写的文件，留下损坏的半成品在磁盘上。握手让 alice 先收尾，再回复"好的关了"，然后干净退出。

### 问题3：第一次运行时关机握手没走完

**原因：** alice 任务做完太快，进入 idle loop 之前 Lead 还没来得及发关机请求，alice 已经退出了。

**解决：** 分两步操作——先 spawn alice 等她完成任务，看到 `[bus] alice → lead` 之后再发关机请求。

**额外观察：** 上次会话遗留在 `.mailboxes/alice.jsonl` 里的 shutdown_request（req_933378）被新的 alice 启动后读到并处理了——说明 MessageBus 是持久化的。

---

## 三、核心数据结构

```python
@dataclass
class ProtocolState:
    request_id: str      # "req_004281"  唯一编号
    type: str            # "shutdown" | "plan_approval"
    sender: str          # 发起方
    target: str          # 接收方
    status: str          # pending | approved | rejected
    payload: str         # 计划文本或关机原因
    created_at: float    # 时间戳

pending_requests: dict[str, ProtocolState] = {}
# key = request_id，value = 状态记录
```

**状态机：**
```
pending → approved
pending → rejected
```

---

## 四、request_id 生成

```python
def new_request_id() -> str:
    return f"req_{random.randint(0, 999999):06d}"
```

和之前各天的 ID 生成对比：
- s12 Task System：`task_{timestamp}_{random}`（时间戳+随机数）
- s13 Background Tasks：`bg_{counter:04d}`（递增计数器）
- s16 Team Protocols：`req_{random:06d}`（纯随机）

---

## 五、完整协议链路

```
Lead                              Alice
  │                                 │
  ├─ request_shutdown("alice")      │
  │   req_id = new_request_id()     │
  │   pending_requests[req_id] =    │
  │     ProtocolState(              │
  │       status="pending")         │
  │   BUS.send(shutdown_request,    │
  │            {request_id:req_id}) │
  │            ──────────────────>  │
  │                                 ├─ handle_inbox_message()
  │                                 │   msg_type == "shutdown_request"
  │                                 │   BUS.send(shutdown_response,
  │                                 │            {request_id:req_id,
  │                                 │             approve:True})
  │            <──────────────────  │
  ├─ match_response()               ├─ return True（停止循环）
  │   找到 pending_requests[req_id] │   退出 idle loop
  │   校验类型匹配                  │   退出线程
  │   status = "approved"           │
```

---

## 六、核心函数详解

### request_shutdown：发起关机请求

```python
def request_shutdown(target: str) -> str:
    req_id = new_request_id()           # 生成唯一ID
    pending_requests[req_id] = ProtocolState(
        request_id=req_id,
        type="shutdown",
        sender="lead",
        target=target,
        status="pending",               # 等待回复
        payload="",
        created_at=time.time(),
    )
    BUS.send("lead", target,
             "Please shut down gracefully.",
             "shutdown_request",
             {"request_id": req_id})    # 消息里带着 request_id
    return f"Shutdown requested: {req_id}"
    # 函数立刻返回，不等回复——和 s13 后台任务同样的异步思路
```

### handle_inbox_message：队友处理协议消息

```python
def handle_inbox_message(name, msg, messages) -> bool:
    msg_type = msg.get("type", "message")
    req_id = msg.get("metadata", {}).get("request_id", "")

    if msg_type == "shutdown_request":
        BUS.send(name, "lead", "Shutting down gracefully.",
                 "shutdown_response",
                 {"request_id": req_id, "approve": True})  # 带上同一个 req_id
        return True   # True = 停止循环，队友退出

    if msg_type == "plan_approval_response":
        approve = msg["metadata"].get("approve", False)
        messages.append({"role": "user",
            "content": "[Plan approved]" if approve else "[Plan rejected]"})
    return False  # False = 继续循环
```

**dispatch 模式：** 按消息类型分发，新增协议只需加 `if` 分支。

### match_response：Lead 处理回复

```python
def match_response(response_type, request_id, approve):
    state = pending_requests.get(request_id)
    if not state:
        return  # 找不到对应请求，忽略

    # 校验类型匹配，防止 plan_approval_response 误触发 shutdown
    if state.type == "shutdown" and response_type != "shutdown_response":
        return
    if state.type == "plan_approval" and response_type != "plan_approval_response":
        return

    # 防止重复处理——和 s14 的 _last_fired 同样的思路
    if state.status != "pending":
        return

    # 更新状态
    state.status = "approved" if approve else "rejected"
```

---

## 七、s15 vs s16：idle loop 的区别

**s15：** LLM 返回非 `tool_use` → 直接退出

**s16：** LLM 返回非 `tool_use` → 进入 idle loop

```python
if response.stop_reason != "tool_use":
    # idle loop：每秒检查收件箱
    while not shutdown_requested:
        time.sleep(1)
        inbox = BUS.read_inbox(name)
        if not inbox:
            continue
        for msg in inbox:
            if msg.get("type") == "shutdown_request":
                should_stop = handle_inbox_message(name, msg, messages)
                if should_stop:
                    shutdown_requested = True
                    break
        # 收到新任务消息 → break 回到 LLM turn
```

队友完成任务后**不退出**，而是等在那里，随时接收新指令或关机请求。真实 CC 在进入 idle 时还会发 `idle_notification` 给 Lead，告知"我空闲了"。

---

## 八、实际运行结果

```
[teammate] alice spawned as Backend Developer
[bus] alice → lead: (shutdown_response) Shutting down gracefully.
[protocol] alice approved shutdown (req_933378)   ← 握手完整
[bus] alice → lead: (result) Done.
[teammate] alice finished

> check_inbox
[protocol] shutdown ✓ (req_933378: approved)      ← status 更新成功
```

还观察到：上次会话遗留的 `req_933378` 被新的 alice 读到并处理——MessageBus 文件持久化的副作用。

---

## 九、知识串联

| 机制 | 来自 | s16 的体现 |
|------|------|-----------|
| MessageBus 文件收件箱 | s15 | shutdown_request/response 通过 BUS 传递 |
| 异步不等待 | s13 Background Tasks | request_shutdown 发完立刻返回 |
| 防重复处理 | s14 `_last_fired` | `if state.status != "pending": return` |
| 消息注入 messages | s14 Cron | inbox 消息注入到 history |
| dispatch 模式 | s02 Tool dispatch map | 按消息类型路由到处理器 |

---

## 十、相对 s15 的变更

| 组件 | s15 | s16 |
|------|-----|-----|
| 协调方式 | 松散文本消息 | 结构化 request-response 协议 |
| 请求追踪 | 无 | ProtocolState + pending_requests |
| 消息路由 | 全部当文本处理 | dispatch 按类型分发 |
| 关机 | 自然退出 | request_id 握手 |
| 队友生命周期 | 最多10轮退出 | idle loop 等待新指令 |
| 新消息类型 | message, result | + shutdown_request/response, plan_approval_request/response |

---

## 十一、面试题

**Q1：为什么需要 request_id，消息里有 from/to 不够吗？**

from/to 只说明谁发给谁，无法区分同一对 Agent 之间的多个并发请求。比如 Lead 同时给 alice 发了关机请求和计划审批请求，alice 回复时 Lead 不知道回复对应哪个请求。request_id 给每个请求分配唯一编号，回复带着同一个 ID 回来，Lead 能精确匹配。

**Q2：match_response 为什么要校验类型匹配？**

防止不同类型的回复意外触发错误的状态更新。比如一个 plan_approval_response 不应该把 shutdown 请求标记为 approved。类型校验保证只有正确类型的回复才能更新对应请求的状态。

**Q3：idle loop 和 s14 queue_processor_loop 有什么相似之处？**

两者都是"等待外部事件，有事件就处理，没有就继续等"的模式。queue_processor_loop 每0.2秒检查 cron_queue，idle loop 每秒检查收件箱。都用 `time.sleep` + 循环轮询实现，都通过某个条件（队列非空/收件箱有消息）触发后续动作。

**Q4：为什么 handle_inbox_message 返回 bool，而不是直接在里面退出线程？**

返回 True/False 让调用方决定是否停止，而不是在函数内部强制退出。这样 handle_inbox_message 只负责处理消息逻辑，不耦合线程生命周期管理，更干净。调用方收到 True 后设置 `shutdown_requested = True`，在合适的时机退出循环。

---

## 十二、下一步：Day 18 — s17 Autonomous Agents

s15-s16 中 Lead 需要手动给每个队友分配任务。能不能让队友自己看任务列表、自己认领？Lead 只需要创建任务，队友自己发现、自己认领、自己完成。

s17 Autonomous Agents → 队友自组织，不需要领导分配。