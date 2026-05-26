# Day 7 — 阶段综合回顾 学习笔记

**日期**：2026-05-18  
**用时**：约 2 小时  
**文件**：`try/day07_review.py`

---

## 今天做了什么

不看代码，从零手写一个代码审查 Agent，包含：
- `read_file`、`list_dir`、`todo`、`load_skill` 四个工具
- `TodoManager` 计划追踪
- `micro_compact` 上下文压缩
- 完整 `agent_loop`

---

## 诚实评估：哪些会写，哪些不会

### ✅ 自己能写出来的

| 内容 | 说明 |
|------|------|
| `read_file` / `list_dir` 函数 | 基础 Python 文件操作，熟练 |
| `TodoManager.render()` | 自己写出来的，真正掌握 |
| `TodoManager.update()` 简化版 | 理解了核心逻辑 |
| `TOOL_HANDLERS` 字典 | dispatch map 模式记住了 |
| `micro_compact` 三步逻辑 | 推导过，能写出来 |
| `agent_loop` 骨架 | while True + stop_reason 判断 |
| tool_result 的构造 | type/tool_use_id/content 记住了 |

### ❌ 还需要提示才能写的

| 内容 | 原因 | 下次怎么办 |
|------|------|----------|
| `todo` 工具的 schema | input_schema 嵌套太复杂，记不住 | 理解结构，不需要背，用时查 |
| `client.messages.create` 的参数 | 用多了会记住 | model/max_tokens/tools/messages 四个 |
| `load_skill` 的完整实现 | SkillLoader 类复杂 | 简化版字典替代即可 |

---

## 最终代码结构

```python
# 1. 工具函数
def read_file(path): ...
def list_dir(path): ...
def load_skill(name): ...  # 简化版，字典存技能内容

# 2. TodoManager
class TodoManager:
    def update(self, items): self.items = items; return self.render()
    def render(self): ...  # [x]/[>]/[ ] 格式化

# 3. 注册
TODO = TodoManager()
TOOLS = [...]          # 四个工具的 schema
TOOL_HANDLERS = {...}  # dispatch map

# 4. 压缩
def micro_compact(messages): ...  # 旧 tool_result → 占位符

# 5. 主循环
def agent_loop(user_message):
    messages = [{"role": "user", "content": user_message}]
    while True:
        micro_compact(messages)
        response = client.messages.create(...)
        messages.append({"role": "assistant", "content": response.content})
        if response.stop_reason != "tool_use":
            print(最终结果); return
        results = []
        for block in response.content:
            if block.type == "tool_use":
                output = TOOL_HANDLERS[block.name](**block.input)
                results.append({type, tool_use_id, content})
        messages.append({"role": "user", "content": results})
```

---

## 关于"知道怎么做但写不出来"这个问题

这是正常的学习阶段——**识别性理解**和**生成性理解**的差距。

看别人代码能看懂 ≠ 自己能写出来。

今天的收获：
- 找出了真正的盲点：复杂 schema 格式、API 参数名
- 发现了真正掌握的：dispatch map、micro_compact 逻辑、agent_loop 骨架
- **盲点不多，而且都是可以查文档的东西，不是逻辑问题**

面试时最重要的不是背代码，而是能说清楚：
- 为什么这样设计（dispatch map 开闭原则）
- 遇到了什么问题（循环引用、Windows DLL、token超限）
- 怎么解决的（if/else打破循环引用、micro_compact压缩）

---

## Phase 1（Day 1-7）完整掌握的机制

```
s01 Agent Loop     → stop_reason 驱动，Model 决策代码执行
s02 Tool Use       → dispatch map，工具注册与 loop 解耦
s03 TodoWrite      → 数据结构约束代替 prompt 约束
s04 Subagents      → 独立 messages[]，只返回结论
s05 Skill Loading  → 两层注入，system prompt 保持精简
s06 Context Compact → 三层压缩，micro/auto/磁盘备份
```

---

## 明天计划

- Day 8：s07 Tasks，文件型任务持久化
- 重点：任务 DAG、断点续跑、幂等性
- 和今天 TodoManager 的区别：Todo 在内存，Tasks 在磁盘，重启后能继续