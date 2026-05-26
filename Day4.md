# Day 4 — s04 Subagents / 子代理 学习笔记

**日期**：2026-05-15  
**用时**：约 2 小时  
**文件**：`try/S01Calculator.py`（在 Day 3 基础上改造）

---

## 今天学了什么

### 核心概念

单个 Agent 处理多文件任务时，所有内容堆在同一个 `messages[]`，会导致两个问题：
1. **context 被撑满**——messages 越来越长，超出 token 限制
2. **噪音干扰**——分析文件3时 messages 里还带着文件1、2的所有细节，对当前任务毫无用处

s04 的解法是**子代理**：每个子任务开一个全新的 `messages[]`，互不干扰，跑完只把结论返回给主 Agent。

### 整体架构

```
主 Agent（agent_loop）
    ↓ 遇到 block.name == "task"
调用 run_subagent(prompt)
    ↓ 子代理用独立 messages[] 跑完任务
只返回最终文字给主 Agent（sub_messages 丢弃）
    ↓ 主 Agent 把结论作为 tool_result 继续
汇总所有子代理结果
```

### run_subagent 关键代码

```python
def run_subagent(prompt: str) -> str:
    sub_messages = [{"role": "user", "content": prompt}]  # 全新 context

    for _ in range(30):  # 安全限制，防止死循环
        response = client.messages.create(
            model=MODEL,
            max_tokens=8096,
            tools=TOOLS,
            messages=sub_messages
        )
        sub_messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason != "tool_use":
            break

        results = []
        for block in response.content:
            if block.type == "tool_use":
                handler = TOOL_HANDLERS.get(block.name)
                output = handler(**block.input) if handler else f"Unknown tool: {block.name}"
                results.append({
                    "type": "tool_result",
                    "tool_use_id": block.id,
                    "content": str(output)
                })
        sub_messages.append({"role": "user", "content": results})

    # 只返回最终文字，sub_messages 全部丢弃
    return "".join(b.text for b in response.content if hasattr(b, "text")) or "(no summary)"
```

### agent_loop 里处理 task

```python
for block in response.content:
    if block.type == "tool_use":
        if block.name == "task":
            output = run_subagent(block.input["prompt"])  # 单独处理
        else:
            output = TOOL_HANDLERS[block.name](**block.input)
```

`task` 不放进 `TOOL_HANDLERS`，在 agent_loop 里单独 if/else 处理，避免循环引用。

### 三个关键区别（vs 普通 agent_loop）

| 对比项 | agent_loop | run_subagent |
|--------|-----------|--------------|
| 循环 | `while True` | `for _ in range(30)`，有安全上限 |
| 工具集 | 完整 TOOLS | 可以是子集（最小权限原则） |
| 结束 | 打印结果 return | return 文字给调用方，messages 丢弃 |

---

## 遇到的问题 & 解决方式

| 问题 | 原因 | 解决方式 |
|------|------|----------|
| TOOL_HANDLERS 和 run_subagent 循环引用 | 两者互相依赖，谁在前面都会报错 | task 不放进 TOOL_HANDLERS，agent_loop 里单独 if/else 处理 |
| agent_loop 里先调用 TOOL_HANDLERS 再判断 task | 顺序写错，task 不在字典里会 KeyError | 改成先 if task 再 else 走 dispatch map |

---

## 与前置知识的联系

| 前置知识 | 联系 | 区别 |
|----------|------|------|
| Day 3 TodoManager | 都是拆分任务 | Todo 是单 Agent 内部追踪进度，Subagent 是真正开新 context 执行 |
| LangGraph subgraph（Week1） | 都是子任务独立执行 | LangGraph subgraph 共享部分 state，Subagent 的 messages 完全隔离丢弃 |
| Python 函数调用 | run_subagent 就是一个普通函数调用 | 但内部是完整的 agent loop，循环套循环 |

**核心收获**：子代理不是新进程，就是在代码里再调用一次 agent_loop，只是用全新的 messages。**循环套循环，但 context 完全隔离。** 主 Agent 只收到一句话的结论，不被子代理的过程污染。

---

## 面试可能会问

**Q1：子代理和主代理的区别是什么？**  
A：本质上都是 agent loop，区别有三：子代理有最大迭代次数限制（防死循环）；子代理的工具集可以是主代理的子集（最小权限）；子代理结束后只返回最终文字，messages 全部丢弃，不会污染主 Agent 的 context。

**Q2：为什么子代理的 messages 要丢弃？**  
A：context 隔离。子代理可能跑了20轮、积累了几千 token 的过程记录，这些对主 Agent 没有价值。只返回最终结论，主 Agent 的 messages 保持干净，不会被无关内容撑满。

**Q3：最小权限原则在这里怎么体现？**  
A：子代理用 CHILD_TOOLS，工具集比主 Agent 少。比如子代理只能读文件，不能写文件、不能执行 bash。这样即使子代理被恶意 prompt 注入，破坏范围也有限，不会影响整个系统。

**Q4：为什么 run_subagent 用 for range(30) 而不是 while True？**  
A：安全限制。如果子代理陷入死循环（比如工具一直报错，Model 一直重试），while True 永远出不来。range(30) 保证最多30轮强制退出，防止子代理卡死拖垮整个程序。

**Q5：这和 Hierarchical Agent 架构是什么关系？**  
A：就是 Hierarchical Agent 的最简实现——主 Agent 负责规划和协调，子 Agent 负责执行具体任务。主 Agent 不关心子 Agent 怎么做，只关心结果。这是 Agent 系统横向扩展的基础模式。

---

## s01 → s02 → s03 → s04 进化总结

```
s01：最小 loop，一个工具
s02：dispatch map，多工具可扩展
s03：TodoManager，Agent 有计划能力
s04：Subagents，上下文隔离，hierarchical 架构

每次只加一个机制，loop 核心始终不变。
```

---

## 明天计划

- s05 Skills：按需知识加载
- 重点：为什么不把所有知识塞进 system prompt
- 对比今天的 Subagent（隔离 context）和 Skill Loading（按需注入知识）的异同