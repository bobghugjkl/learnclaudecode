# Day 6 — s06 Context Compact / 上下文压缩 学习笔记

**日期**：2026-05-17  
**用时**：约 1.5 小时  
**文件**：`agents/s06_context_compact.py`

---

## 今天学了什么

### 核心概念

Agent 每跑一轮 messages 就增长，工具调用内容特别占地方——`read_file` 返回几百行文件，`bash` 返回大量日志，全堆在 messages 里。超出 token 上限不是说胡话，而是 **API 直接报错，程序崩溃**。

s06 用三层压缩策略解决这个问题，在 agent_loop 每轮开始前触发：

```python
while True:
    micro_compact(messages)      # Layer 1：每轮都跑
    if estimate_tokens(messages) > THRESHOLD:
        messages[:] = auto_compact(messages)  # Layer 2：超限才触发
    response = client.messages.create(...)
```

### 三层压缩策略

**Layer 1 — micro_compact（每轮都跑）**

把旧的 tool_result 替换成一句占位符，保留最近 `KEEP_RECENT`（=3）条完整内容：

```python
# 原来
tool_result: "import os\nimport anthropic\n...（500行文件内容）"

# 压缩后
tool_result: "[Previous: used read_file]"
```

特例：`read_file` 的结果永远不压缩，因为是参考资料，压缩后 Agent 只能重新读一遍，浪费工具调用。

**Layer 2 — auto_compact（token > 50000 时触发）**

用 LLM 把整个 messages 摘要压缩成一段话，替换全部 messages：

```python
# 压缩前：几十条 messages，几万 token
# 压缩后：
messages = [
    {"role": "user", "content": "[Conversation compressed]\n\n{summary}"}
]
```

**Layer 3 — 磁盘备份**

auto_compact 触发时自动把完整记录保存到 `transcript_{timestamp}.jsonl`，人工可以回溯查看，不丢历史。

### token 估算

```python
def estimate_tokens(messages: list) -> int:
    return len(str(messages)) // 4  # 粗略：4字符 ≈ 1 token
```

粗略估算，误差 ±20%，但足够判断是否接近阈值。

### PRESERVE_RESULT_TOOLS

```python
PRESERVE_RESULT_TOOLS = {"read_file"}
```

只有 `read_file` 的结果不压缩。`bash` 输出用完即弃，可以压缩；文件内容是参考资料，可能后续还需要引用。

---

## 遇到的问题 & 解决方式

| 问题 | 原因 | 解决方式 |
|------|------|----------|
| DLL load failed，应用程序控制策略阻止 | Claude Code 在后台运行，占用了 pydantic_core DLL，Windows 锁住文件 | 完全退出 Claude Code 再跑 |
| Windows 没有 grep | PowerShell 不支持 Linux 命令 | 用 `Select-String -Path xxx -Pattern xxx` |
| auto_compact 没有触发 | THRESHOLD = 50000，正常对话远达不到 | 正常，理解机制即可，不需要强行触发 |

---

## 代码逐行拆解

### micro_compact 完整流程

**第一步：找出所有 tool_result**

tool_result 在 messages 里的位置：role=user 且 content 是列表的消息里。需要两层循环：

```python
tool_results = []
for msg in messages:
    if msg["role"] == "user" and isinstance(msg.get("content"), list):
        for part in msg["content"]:
            if isinstance(part, dict) and part.get("type") == "tool_result":
                tool_results.append(part)
```

为什么要 `isinstance(msg.get("content"), list)`？因为 role=user 的消息有两种：普通字符串输入 和 tool_result 列表，用 isinstance 区分。

**第二步：取旧的部分**

```python
to_clear = tool_results[:-KEEP_RECENT]  # 除了最后3条，其余都是旧的
```

例子：
```python
tool_results = [r0, r1, r2, r3, r4]
tool_results[:-3]  →  [r0, r1]      # 旧的，要压缩
tool_results[-3:]  →  [r2, r3, r4]  # 新的，保留
```

**第三步：替换旧的 content**

```python
for result in to_clear:
    # 跳过内容太短的（压缩没意义）
    if len(result.get("content", "")) <= 100:
        continue
    # 跳过 read_file（参考资料不能压缩）
    tool_name = tool_name_map.get(result.get("tool_use_id", ""), "unknown")
    if tool_name in PRESERVE_RESULT_TOOLS:
        continue
    # 直接改掉 content，因为 result 是原始 dict 的引用
    result["content"] = f"[Previous: used {tool_name}]"
```

`result` 是 messages 里那个 dict 的引用，直接改它就是改 messages 里的原始数据，不需要返回值。

### tool_name_map 为什么要反查

tool_result 本身只有 `tool_use_id`，不知道自己是哪个工具返回的。工具名在 assistant 消息的 tool_use block 里：

```python
# assistant 消息
ToolUseBlock(id="x1", name="read_file", ...)
ToolUseBlock(id="x2", name="bash", ...)

# tool_result
{"tool_use_id": "x1", "content": "文件内容..."}  # 只有 id，没有工具名
```

所以先建映射字典：
```python
tool_name_map = {"x1": "read_file", "x2": "bash"}
```

再通过 tool_use_id 查工具名，判断要不要压缩。

### auto_compact 四步

```python
def auto_compact(messages: list) -> list:
    # 1. 保存完整记录到磁盘（可审计）
    with open(transcript_path, "w") as f:
        for msg in messages:
            f.write(json.dumps(msg, default=str) + "\n")
    # default=str：遇到不认识的对象（Anthropic Block）转成字符串

    # 2. 取最近 80000 字符（防止摘要请求本身超限）
    conversation_text = json.dumps(messages, default=str)[-80000:]

    # 3. 调 LLM 生成摘要（普通调用，不带 tools）
    response = client.messages.create(
        model=MODEL,
        messages=[{"role": "user", "content": "Summarize...\n\n" + conversation_text}],
        max_tokens=2000,
    )

    # 4. 返回一条消息替换全部 messages
    return [{"role": "user", "content": f"[Compressed]\n\n{summary}"}]
```

### `messages[:] =` vs `messages =`

```python
history = []
agent_loop(history)  # history 和 messages 指向同一个列表

# 函数内部
messages[:] = auto_compact(messages)  # ✅ 原地替换，history 也变了
messages = auto_compact(messages)     # ❌ 只改了局部变量，history 不变
```

### estimate_tokens 为什么除以4

英文平均4-5字符=1 token，中文1-2字符=1 token，综合约4字符≈1 token。粗略估算，误差±20%，目的只是判断是否接近阈值，不需要精确。

---

## 与前置知识的联系

| 前置知识 | 联系 | 区别 |
|----------|------|------|
| Day 5 Skill Loading | 都是控制 context 大小 | Skill Loading 控制注入量（按需加载），Context Compact 处理已有内容（压缩历史） |
| LangGraph Memory（Week1） | 都是管理对话历史 | LangGraph 用 checkpoint 存完整 state，这里用摘要压缩减小体积 |
| Python list 原地修改 | `messages[:] = auto_compact(messages)` | `messages[:] =` 是原地替换列表内容，和 `messages =` 重新赋值不同，外部引用不会断 |

**核心收获**：`messages[:] = new_list` 和 `messages = new_list` 的区别很重要——前者原地修改，外部持有同一个列表的引用不会断；后者重新绑定，外部引用还是指向旧列表。auto_compact 用 `messages[:] =` 正是为了保证外部的 history 列表也被更新。

---

## 面试可能会问

**Q1：context 超出 token 上限会怎样？**  
A：API 直接报错返回错误码，不是说胡话。所以必须主动管理 context，不能等到超限再处理。

**Q2：micro_compact 和 auto_compact 的区别？**  
A：micro_compact 每轮都跑，只替换旧的 tool_result 为占位符，messages 结构不变，损失最小；auto_compact 在 token 超限时触发，用 LLM 把整个对话摘要压缩成一段话替换所有 messages，损失较大但效果彻底。两者是递进关系，先用 Layer 1 日常维护，Layer 1 压不住了才用 Layer 2。

**Q3：为什么 read_file 的结果不能压缩？**  
A：read_file 的内容是参考资料，Agent 后续可能还需要引用文件内容。压缩掉之后 Agent 发现内容没了，只能再调一次 read_file，白白浪费一次工具调用和 token。bash 的输出用完即弃，没有这个问题。

**Q4：auto_compact 为什么要把记录保存到磁盘？**  
A：压缩会丢失细节，保存 transcript.jsonl 是为了可审计——出了问题可以回溯完整对话记录，排查 Agent 做了什么决策。这也是生产环境 Agent 的基本要求：所有操作可追溯。

**Q5：`messages[:] = auto_compact(messages)` 为什么不写成 `messages = auto_compact(messages)`？**  
A：`messages[:] =` 是原地替换列表内容，外部持有同一个列表的引用也会更新；`messages =` 只是把局部变量重新绑定到新列表，外部的 history 变量还是指向旧列表，压缩不生效。

---

## s01 → s06 进化总结

```
s01：最小 loop，一个工具
s02：dispatch map，多工具可扩展
s03：TodoManager，计划能力
s04：Subagents，上下文隔离
s05：Skill Loading，按需知识注入
s06：Context Compact，上下文压缩，支持长时间运行

每次只加一个机制，loop 核心始终不变。
```

---

## 明天计划（Day 7 阶段综合回顾）

- 不看代码，从零手写一个代码审查 Agent
- 工具集：read_file、list_dir、todo、load_skill
- 要有 micro_compact 保护
- 找出哪些地方还不清楚，针对性补充