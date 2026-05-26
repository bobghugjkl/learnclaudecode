# Day 16 — s15 Agent Teams 完整学习笔记

> 学习日期：2026-05-25
> 项目：shareAI-lab/learn-claude-code
> 本节文件：`s15_agent_teams/code.py`

---

## 一、今天学了什么

**核心主题：一个 Agent 搞不定的任务，组队来——Lead + 多个队友线程，通过文件收件箱异步通信。**

s06 的子 Agent 是临时工，叫来干一件事就走。s15 的队友是同事，有自己的收件箱，可以持续双向通信。

---

## 二、今天遇到的问题和理解过程

### 问题1：不理解为什么用文件传消息而不是内存字典

**引导后的理解：**

内存字典多线程同时写会冲突（s13 为此专门加了 `threading.Lock()`）。

文件系统天然避免冲突：
```
alice.jsonl  ← 只有别人往这里写，alice 只读这个
bob.jsonl    ← 只有别人往这里写，bob 只读这个
lead.jsonl   ← 只有别人往这里写，lead 只读这个
```

每个文件只有一个读者，写入用 `append` 模式，天然不冲突。和 s12 一样，文件还能跨会话保留。

### 问题2：为什么队友每轮开始前检查收件箱

**引导后的理解：**

如果等10轮跑完再看收件箱，Lead 中途发来"方向改了"，alice 已经把任务做完了，白做了。每轮开始前检查 = 及时响应，不做无用功。

---

## 三、子 Agent vs 队友对比

| | s06 子 Agent | s15 队友 |
|---|---|---|
| 生命周期 | 一次性，用完销毁 | 多轮（教学版限10轮） |
| 通信 | 只回传结论 | 异步收件箱，随时通信 |
| 上下文 | 完全隔离 | 通过消息共享信息 |
| 类比 | 临时工 | 同事 |

---

## 四、完整架构

```
主线程（Lead）
│
├── agent_loop（处理用户输入）
│     └── 每轮结束后检查 lead 收件箱
│           → 有消息就注入 history
│
├── spawn_teammate("alice", ...)
│     └── 新建 daemon 线程
│           └── alice 自己的 agent_loop
│                 ├── 每轮开始前检查 alice 收件箱
│                 ├── 执行工具（bash/read/write/send_message）
│                 └── 完成后 BUS.send("alice", "lead", summary)
│
└── MessageBus（BUS）
      ├── .mailboxes/lead.jsonl
      ├── .mailboxes/alice.jsonl
      └── .mailboxes/bob.jsonl
```

---

## 五、MessageBus 详解

```python
class MessageBus:
    def send(self, from_agent, to_agent, content, msg_type="message"):
        msg = {"from": from_agent, "to": to_agent,
               "content": content, "type": msg_type,
               "ts": time.time()}
        inbox = MAILBOX_DIR / f"{to_agent}.jsonl"
        with open(inbox, "a") as f:              # append模式，不覆盖
            f.write(json.dumps(msg) + "\n")      # 每条消息一行JSON

    def read_inbox(self, agent):
        inbox = MAILBOX_DIR / f"{agent}.jsonl"
        if not inbox.exists():
            return []
        msgs = [json.loads(line) for line in inbox.read_text().splitlines()]
        inbox.unlink()  # 消费式：读完删除，防止重复处理
        return msgs
```

**`.jsonl` 格式：** 每行一个 JSON 对象，适合 append 写入、逐行读取。

**消费式读取：** 读完就删（`inbox.unlink()`），不会重复处理同一条消息。

---

## 六、消息流向

```
Lead → BUS.send("lead", "alice", "帮我建数据库")
                    ↓
             alice.jsonl 追加一行
                    ↓
alice 线程下一轮开始 → BUS.read_inbox("alice") → 看到消息 → 执行
                    ↓
alice 完成 → BUS.send("alice", "lead", "建好了")
                    ↓
             lead.jsonl 追加一行
                    ↓
Lead 主循环结束 → BUS.read_inbox("lead") → 注入 history → LLM 看到
```

---

## 七、spawn_teammate_thread 详解

```python
def spawn_teammate_thread(name: str, role: str, prompt: str) -> str:
    system = f"You are '{name}', a {role}. Use tools to complete tasks."

    def run():
        messages = [{"role": "user", "content": prompt}]
        sub_tools = [bash, read_file, write_file, send_message]  # 简化工具集
        for _ in range(10):                    # 最多10轮，防无限循环
            # 每轮开始前检查收件箱
            inbox = BUS.read_inbox(name)
            if inbox:
                messages.append({"role": "user",
                    "content": f"<inbox>{json.dumps(inbox)}</inbox>"})
            response = client.messages.create(
                model=MODEL, system=system,
                messages=messages[-20:],       # 只保留最近20条，控制上下文
                tools=sub_tools, max_tokens=8000)
            # 执行工具...
        # 完成后自动汇报给 Lead
        BUS.send(name, "lead", summary, "result")

    threading.Thread(target=run, daemon=True).start()
```

**队友的简化工具集：** bash、read_file、write_file、send_message。没有 spawn_teammate（队友不能再生队友）。

**`messages[-20:]`：** 只保留最近20条消息，防止队友自己的上下文也撑爆。

---

## 八、Lead 的 inbox 注入

```python
# 主循环结束后
inbox = BUS.read_inbox("lead")
if inbox:
    inbox_text = "\n".join(
        f"From {m['from']}: {m['content'][:200]}" for m in inbox)
    history.append({"role": "user",
                    "content": f"[Inbox]\n{inbox_text}"})
```

和 s14 cron 任务注入是同样的思路：**把外部事件注入到 messages 里，让 LLM 感知到**。

---

## 九、实际运行结果

```
> spawn_teammate
  [teammate] alice spawned as backend developer
  [bus] alice → lead: The schema.sql file has been created...
  [teammate] alice finished
```

- alice 线程独立启动，不阻塞 Lead
- alice 完成后通过 MessageBus 发消息给 Lead
- s14 的 cron 任务（`[cron fire]`）同时在触发——各层机制互不干扰

**cron 任务持续触发的原因：** s14 注册的 durable 任务写进了 `.scheduled_tasks.json`，s15 启动时 `load_durable_jobs()` 把它加载回来了，继续触发。

---

## 十、知识串联

| 机制 | 来自 | s15 的体现 |
|------|------|-----------|
| daemon 线程 | s13 | 每个队友跑在 daemon 线程里 |
| 文件持久化 | s12 Task System | .mailboxes/*.jsonl |
| 消息注入到 messages | s14 Cron | inbox 注入到 history |
| 上下文隔离 | s06 Subagent | 每个队友有自己独立的 messages |
| threading.Lock | s13 | cron_lock、agent_lock |

---

## 十一、相对 s14 的变更

| 组件 | s14 | s15 |
|------|-----|-----|
| Agent 数量 | 1 | 1 Lead + N 队友线程 |
| 通信 | 无 | MessageBus + .mailboxes/*.jsonl |
| 新类 | — | MessageBus |
| 新工具 | 11个 | + spawn_teammate, send_message, check_inbox（14个） |
| 队友工具 | — | bash, read_file, write_file, send_message（4个） |

---

## 十二、面试题

**Q1：s06 子 Agent 和 s15 队友最本质的区别是什么？**

子 Agent 是一次性的，叫来干一件事，只回传结论，没有持续通信能力。队友有文件收件箱，Lead 和队友可以随时双向发消息，队友能在执行过程中接收新指令，完成后汇报结果。

**Q2：MessageBus 为什么用文件而不是内存字典？**

多线程同时写同一个内存字典会冲突，需要加锁。文件系统中每个 Agent 只写别人的收件箱、只读自己的收件箱，天然不冲突。另外文件可以跨会话保留，重启后收件箱里未读的消息还在。

**Q3：`read_inbox` 为什么读完就删（消费式）？**

防止重复处理。如果不删除，下次再调用 `read_inbox` 还会看到同一批消息，导致 Agent 重复响应同一条指令。消费式读取保证每条消息只处理一次。

**Q4：队友为什么最多只跑10轮？**

防止队友无限循环消耗 API token。真实 CC 用 idle loop：队友跑完一轮发 `idle_notification` 给 Lead，然后等收件箱有新消息才继续，收到 `shutdown_request` 才退出。教学版简化为最多10轮。

---

## 十三、下一步：Day 17 — s16 Team Protocols

队友能干活、能通信了。但如果 Lead 想让 alice 关机，直接杀线程会留下写到一半的文件。

s16 Team Protocols → 关机握手与消息约定，体面地结束协作。