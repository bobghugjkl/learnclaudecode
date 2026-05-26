# Day 1 — s01 The Agent Loop 学习笔记

**日期**：2026-05-13  
**用时**：约 2 小时  
**文件**：`try/S01Calculator.py`

---

## 今天学了什么

### 核心概念

Agent Loop 的本质是一个 while 循环，由 Model 的 `stop_reason` 驱动。Model 想用工具时返回 `"tool_use"`，代码执行工具后把结果塞回 `messages`，再次调用 LLM；Model 说完了返回 `"end_turn"`，循环退出。**Model 决定什么时候停，代码只负责执行。**

工具结果必须以 `role: "user"` 塞回 messages，这是 Anthropic 协议的特点（OpenAI 用独立的 `tool` role）。Model 通过 content 里的 `type: "tool_result"` 区分这是工具结果还是真人输入。

### 核心流程图

```
user 输入
    ↓
调用 LLM
    ↓
stop_reason == "tool_use"?
    ↓ 是                        ↓ 否 (end_turn)
执行工具                       打印回答，return
构造 tool_result
塞回 messages (role: user)
    ↓
再次调用 LLM ←────────────────┘
```

### 关键代码

```python
def agent_loop(user_message: str):
    messages = [{"role": "user", "content": user_message}]

    while True:
        response = client.messages.create(
            model=MODEL,
            max_tokens=1024,
            tools=TOOLS,
            messages=messages
        )

        # assistant 的回应（可能包含 tool_use block）塞入 messages
        messages.append({"role": "assistant", "content": response.content})

        # 终止条件：Model 不再调工具
        if response.stop_reason != "tool_use":
            print(response.content[0].text)
            return

        # 执行工具，收集所有结果
        results = []
        for block in response.content:
            if block.type == "tool_use":
                output = run_calculator(block.input["expression"])
                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,   # 配对机制，对应 Model 发出的那次调用
                    "content": output
                })

        # 工具结果以 role: user 塞回去
        messages.append({"role": "user", "content": results})
```

### tool_use_id 配对机制

Model 每次发出工具调用都带一个唯一 `id`，返回结果时必须带同样的 `id`。  
Model 一次可以发出多个工具调用（本次就发了两个），`for block in response.content` 全部处理，`tool_use_id` 保证每个结果对应正确的调用。

### messages 最终结构（本次运行）

```
第1条  role: user       → "请帮我计算..."
第2条  role: assistant  → [tool_use: calculator x2]
第3条  role: user       → [tool_result x2]         ← 代码塞的，不是人输入的
第4条  role: assistant  → "计算结果如下：..."
```

### tool schema 两层 description

```python
{
    "description": "计算一个数学表达式",   # 告诉 Model 要不要调这个工具
    "input_schema": {
        "properties": {
            "expression": {
                "description": "要计算的表达式"  # 告诉 Model 参数怎么填
            }
        }
    }
}
```

两个都要写清楚，Model 靠这两层描述决定"调不调"和"怎么调"。

---

## 遇到的问题 & 解决方式

| 问题 | 原因 | 解决方式 |
|------|------|----------|
| API 请求卡住不动 | 在日本直连 Anthropic API 需要代理 | 换用 DeepSeek，设置 base_url |
| block 是什么 | response.content 是列表，每个元素是一个 block | 理解 text block 和 tool_use block 的区别 |
| 工具结果为什么 role 是 user | Anthropic 协议设计，tool_result 通过 user 消息传递 | 记住这是协议规定，content 里的 type 字段区分来源 |

---

## 与前置知识的联系

| 前置知识 | 联系 | 区别 |
|----------|------|------|
| Week1 Day3 Function Calling | 同样是 while 循环 + 工具执行 | OpenAI 用 `finish_reason=="tool_calls"`，Anthropic 用 `stop_reason=="tool_use"`；工具结果的 role 也不同 |
| LangChain AgentExecutor | 底层也是这个循环 | LangChain 把循环封装隐藏了，这里是手写裸循环，看得到每一步 |
| FastAPI 流式输出 | 都是和 LLM 的交互 | 流式是 chunk by chunk 接收，这里是等完整响应 |

**核心收获**：LangChain/LangGraph 帮你隐藏了这个循环，但底层就是这个。手写一遍之后，以后看任何 Agent 框架都能理解它在做什么。

---

## 面试可能会问

**Q1：Agent Loop 的终止条件是什么？如果 Model 一直返回 tool_use 会怎样？**  
A：终止条件是 `stop_reason != "tool_use"`。如果 Model 一直调工具，循环不会退出，所以生产环境需要加最大迭代次数限制，比如 `if step > 20: break`。

**Q2：为什么工具结果要用 role: user 塞回去？**  
A：这是 Anthropic messages 协议的设计，role 只有 user 和 assistant 两种。工具结果放在 user 消息里，content 类型设为 `tool_result`，Model 通过 type 字段区分来源，不会混淆。

**Q3：Model 可以一次调用多个工具吗？代码怎么处理？**  
A：可以。response.content 是列表，一次响应里可以有多个 tool_use block。用 `for block in response.content` 遍历处理，用 `tool_use_id` 配对，全部收集到 results 列表后一次性塞回 messages。

**Q4：tool schema 里的 description 有多重要？**  
A：非常重要。工具级 description 决定 Model 要不要调这个工具，参数级 description 决定 Model 怎么填参数。描述写得模糊，Model 就会调错工具或填错参数，这是 Agent 不稳定的常见原因之一。

**Q5：这个 Agent Loop 和 ReAct 框架是什么关系？**  
A：ReAct = Reasoning + Acting，就是 Thought→Action→Observation 的循环。Agent Loop 是 ReAct 的代码实现：Model 输出是 Reasoning，tool_use 是 Action，tool_result 是 Observation，循环往复直到得出答案。

---

## 明天计划

- s02 Tool Use：把 if-else 工具分发改成 dispatch map
- 在今天的基础上新增 `read_file` 和 `list_dir` 两个工具
- 重点理解：为什么 dispatch map 比 if-else 可扩展性更好