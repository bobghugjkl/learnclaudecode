# Day 2 — s02 Tool Use / 工具分发 学习笔记

**日期**：2026-05-14  
**用时**：约 1.5 小时  
**文件**：`try/S01Calculator.py`（在 Day 1 基础上改造）

---

## 今天学了什么

### 核心概念

s02 只做一件事：把 if-else 工具分发改成 dispatch map。  
**Loop 本身不变，变的只是工具的注册和调用方式。**

扩展工具时：
- if-else 模式 → 每次都要改 agent_loop 内部
- dispatch map 模式 → 只往字典加一条，loop 永远不动

这是**开闭原则**的体现：对扩展开放，对修改关闭。

### 关键代码对比

**改造前（if-else，不可扩展）**
```python
for block in response.content:
    if block.type == "tool_use":
        if block.name == "calculator":
            output = run_calculator(block.input["expression"])
        elif block.name == "read_file":
            output = read_file(block.input["path"])
        elif block.name == "list_dir":
            output = list_dir(block.input["path"])
        # 每加一个工具就要改这里
```

**改造后（dispatch map，可扩展）**
```python
TOOL_HANDLERS = {
    "calculator": run_calculator,
    "read_file": read_file,
    "list_dir": list_dir,
}

for block in response.content:
    if block.type == "tool_use":
        output = TOOL_HANDLERS[block.name](**block.input)
        # 永远就这一行，加100个工具也不用改
```

### `**block.input` 解包

```python
block.input = {"path": "/tmp/test.txt"}

# 这两种写法完全等价
read_file(**block.input)
read_file(path="/tmp/test.txt")
```

`**` 把字典的每个 key-value 拆开变成关键字参数。好处是 loop 不需要知道每个工具的参数名，通吃所有工具。

### tool schema 写法

每个工具需要定义：工具级 description（决定 Model 要不要调）和参数级 description（决定 Model 怎么填参数）。

```python
{
    "name": "read_file",
    "description": "读取指定路径的文件内容",       # 工具级：要不要调
    "input_schema": {
        "type": "object",
        "properties": {
            "path": {
                "type": "string",
                "description": "要读取的文件路径"  # 参数级：怎么填
            }
        },
        "required": ["path"]
    }
}
```

---

## 遇到的问题 & 解决方式

| 问题 | 原因 | 解决方式 |
|------|------|----------|
| `block.type == "tool_use"` 不是工具名 | `block.type` 永远是 `"tool_use"`，工具名在 `block.name` | 用 `block.name` 作为 dispatch key |
| TOOL_HANDLERS 报"未解析的引用" | 字典定义在函数上面，IDE 读到字典时函数还没定义 | 把 TOOL_HANDLERS 移到三个函数定义下面 |
| 运行没有任何输出 | `stop_reason: max_tokens`，1024 token 不够 Model 思考 | `max_tokens` 改为 8096 |
| list_dir 复制粘贴写成了 read_file | 粗心 | 仔细检查每个工具调用的函数名 |

---

## 与前置知识的联系

| 前置知识 | 联系 |
|----------|------|
| Week1 Day3 Function Calling | 今天是在昨天 loop 基础上扩展，工具注册方式更工程化 |
| Python 字典 | dispatch map 本质就是字典，函数是一等公民可以作为值存储 |
| `**kwargs` 解包 | `**block.input` 就是字典解包成关键字参数 |

**核心收获**：函数在 Python 里是一等公民——可以存进字典、作为参数传递。dispatch map 利用了这个特性，是工程上非常常见的模式，不只是 Agent，任何需要"根据类型分发处理"的场景都可以用。

---

## 面试可能会问

**Q1：为什么用 dispatch map 而不是 if-else？**  
A：开闭原则。if-else 每次新增工具都要修改 agent_loop 内部逻辑，耦合度高，容易引入 bug。dispatch map 把工具注册和 loop 逻辑解耦，新增工具只需要加一条字典记录，loop 本身不动，可维护性和可扩展性更好。

**Q2：`**block.input` 是什么意思？为什么这样写？**  
A：字典解包，把 `{"path": "/tmp/test.txt"}` 拆成 `path="/tmp/test.txt"` 传给函数。这样 loop 不需要知道每个工具的参数名，一行代码通吃所有工具，是 dispatch map 能工作的关键。

**Q3：`block.type` 和 `block.name` 有什么区别？**  
A：`block.type` 表示这个 block 的类型，只有 `"tool_use"` 和 `"text"` 等固定值；`block.name` 是 Model 调用的具体工具名，比如 `"calculator"`、`"read_file"`。判断是否是工具调用用 `block.type`，判断调用哪个工具用 `block.name`。

**Q4：如果 Model 调用了一个不在 TOOL_HANDLERS 里的工具会怎样？**  
A：`TOOL_HANDLERS[block.name]` 会抛出 `KeyError`，程序崩溃。生产环境需要加防御：
```python
if block.name not in TOOL_HANDLERS:
    output = f"Error: 未知工具 {block.name}"
else:
    output = TOOL_HANDLERS[block.name](**block.input)
```

---

## s01 → s02 变化总结

```
s01：一个工具，写死在 loop 里
s02：多个工具，dispatch map 注册，loop 只有一行调用

变化的：TOOL_HANDLERS 字典 + 工具函数
不变的：agent_loop 内部逻辑
```

这是整个 learn-claude-code 的核心设计哲学：**每个 session 只加一个机制，loop 本身尽量不动。**

---

## 明天计划

- s03 TodoWrite：给 Agent 加计划能力
- 重点：为什么没有计划的 Agent 会"漂移"
- 实现 TodoManager 作为工具嵌入 loop