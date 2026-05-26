# Day 3 — s03 TodoWrite / 计划驱动 学习笔记

**日期**：2026-05-15  
**用时**：约 1.5 小时  
**文件**：`try/S01Calculator.py`（在 Day 2 基础上改造）

---

## 今天学了什么

### 核心概念

没有计划的 Agent 在多步骤任务中会**漂移**——做到一半忘记还有什么没做，或者任务完成了一半就宣告完成。

s03 的解法是给 Agent 配一个"笔记本"——`TodoManager`，作为工具嵌入 loop。Agent 开始前先列出所有步骤，做完一步更新状态，始终知道自己在哪、下一步是什么。

**关键设计哲学**：不靠 prompt 说"请专注"，而是靠数据结构的约束让 Agent 无法不专注。

### TodoManager 设计

官方只用了**一个** `todo` 工具，不是三个分开的 create/update/read。每次调用传入完整的任务列表覆盖，简单可靠。

```python
class TodoManager:
    def update(self, items: list) -> str:
        # 验证 → 保存 → 返回渲染结果
        ...
    
    def render(self) -> str:
        # 格式化输出，Model 能看到当前进度
        ...
```

`render()` 输出示例：
```
[x] #t1: 列出所有文件
[>] #t2: 分析代码质量    ← 当前执行中
[ ] #t3: 写总结报告

(1/3 completed)
```

### 三层验证逻辑

`update()` 里做了三件事：
1. **数量限制**：最多20条
2. **字段验证**：text 不能为空，status 只能是三种值
3. **互斥约束**：同时只能有一个 `in_progress`

### 为什么限制只能一个 in_progress

强迫 Agent 专注——如果允许多个 in_progress，Model 会同时"开始"很多任务但一个都不完成，还是会漂移。限制只能有一个，在协议层面强制 Agent 做完一件事再做下一件事。

### 接入 dispatch map

```python
TODO = TodoManager()

TOOL_HANDLERS = {
    "calculator": run_calculator,
    "read_file": read_file,
    "list_dir": list_dir,
    "todo": TODO.update,   # schema 参数名 items = update() 参数名 items，自动对上
}
```

`**block.input` 解包后正好对上 `update(self, items)` 的参数，loop 不用改任何东西。

### todo 进度可视化

tool_result 返回给 Model，终端看不到。加一行 print 让自己也能看到进度：

```python
if block.name == "todo":
    print("\n📋 Todo 更新:\n" + output)
```

---

## 遇到的问题 & 解决方式

| 问题 | 原因 | 解决方式 |
|------|------|----------|
| 跑完没有 todo 进度条 | 任务不够复杂，Model 觉得不需要用 todo | 换成明确要求使用 todo 的多步骤任务 |
| render 输出看不到 | tool_result 只返回给 Model，不打印到终端 | 在 dispatch 后加 print |

---

## 与前置知识的联系

| 前置知识 | 联系 | 区别 |
|----------|------|------|
| LangGraph 记忆（Week1 Day6） | 都是给 Agent 持久化状态 | LangGraph 用 checkpoint 存完整 state，TodoManager 只存任务列表这一个维度 |
| ReAct 框架 | Todo 是结构化的 CoT，Thought→Action→Observation | ReAct 的 Thought 是自由文本，Todo 是强约束的状态机 |
| Week1 Pydantic 结构化输出 | 都是用结构约束 Model 的输出 | Pydantic 约束最终输出格式，Todo 约束执行过程 |

**核心收获**：用**数据结构约束**代替 **prompt 约束**更可靠。prompt 说"请专注"Model 可能不听，但数据结构层面只允许一个 in_progress，Model 想不专注都做不到。

---

## 面试可能会问

**Q1：为什么要给 Agent 加 todo 机制？直接让它做不行吗？**  
A：没有计划机制的 Agent 在多步骤任务中容易漂移——遗忘步骤、重复执行、提前宣告完成。todo 工具让 Agent 在执行前先列出所有步骤，每步完成后更新状态，相当于给 Agent 配了一个结构化的工作记忆，显著提升复杂任务的完成率。

**Q2：为什么限制同时只能有一个 in_progress？**  
A：防止 Agent 同时"开始"多个任务但一个都不完成。这是在协议层面强制串行执行，比在 prompt 里说"请专注于一个任务"更可靠——数据结构的约束 Model 无法绕过，而 prompt 约束 Model 可能忽略。

**Q3：TodoManager 为什么用一个 update 工具而不是 create/read/update 三个？**  
A：简化接口。每次调用传入完整列表覆盖，Model 不需要知道"现在有哪些任务"再决定"要更新哪一条"，直接给完整的新状态即可。减少工具数量也降低了 Model 选错工具的概率。

**Q4：todo 工具的 tool_result 返回给谁？**  
A：返回给 Model，不是打印到终端。`render()` 的输出作为 tool_result 塞回 messages，Model 下一轮能看到当前进度，知道接下来该做什么。终端要看到进度需要额外加 print。

**Q5：这和 Plan-then-Execute 框架是什么关系？**  
A：TodoWrite 就是 Plan-then-Execute 的实现——先用 todo 工具列出计划（Plan），再逐步执行并更新状态（Execute）。区别是这里的计划是动态的，Agent 执行过程中可以随时修改 todo 列表，更灵活。

---

## s01 → s02 → s03 进化总结

```
s01：一个工具，写死调用，loop 最小可用
s02：多工具，dispatch map，loop 不动
s03：加 TodoManager，Agent 有了计划能力

每次只加一个机制，loop 核心始终不变。
```

---

## 明天计划

- s04 Subagents：子代理，每个子任务独立 messages[]
- 重点：上下文隔离为什么重要
- 对比今天的 TodoManager（单 Agent 内部追踪）和明天的 Subagent（多 Agent 并行）的区别