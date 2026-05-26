# Day 10 — s10 System Prompt / 运行时组装 学习笔记

**日期**：2026-05-21  
**用时**：约 1.5 小时  
**文件**：`s10_system_prompt/code.py`

---

## 核心问题

从 s01 到 s09，system prompt 都是硬编码的字符串：

```python
SYSTEM = f"You are a coding agent at {WORKDIR}. Use tools to solve tasks."
```

随着功能越来越多，这个字符串会变成这样：

```python
SYSTEM = (
    f"You are a coding agent at {WORKDIR}. "
    "Use tools to solve tasks. Act, don't explain. "
    "Before starting any multi-step task, use todo_write. "
    "Skills are available via list_skills and load_skill. "
    "Relevant memories are injected below when available. "
    # ... 加一个能力就多一段，无休止
)
```

三个问题：
1. **换项目要重写整个 prompt**，不知道哪些该改哪些该留
2. **修改一处可能影响全局**，加一段描述可能和前面的指令冲突
3. **每次请求都带全部内容**，即使当前对话用不到某些段落也浪费 token

---

## 解决方案：分段 + 按需拼接 + 缓存

把一大段字符串拆成独立的 section，运行时根据真实状态按需组装。

### PROMPT_SECTIONS：分段定义

```python
PROMPT_SECTIONS = {
    "identity":  "You are a coding agent. Act, don't explain.",
    "tools":     "Available tools: bash, read_file, write_file.",
    "workspace": f"Working directory: {WORKDIR}",
    "memory":    "Relevant memories are injected below when available.",
}
```

每个 section 独立维护。修改 `tools` 不影响 `identity`，新增 section 不动其他的。

### assemble_system_prompt：按需拼接

```python
def assemble_system_prompt(context: dict) -> str:
    sections = []

    # 始终加载——每轮都需要的
    sections.append(PROMPT_SECTIONS["identity"])
    sections.append(PROMPT_SECTIONS["tools"])
    sections.append(PROMPT_SECTIONS["workspace"])

    # 按需加载——基于真实状态，不是猜关键词
    memories = context.get("memories", "")
    if memories:
        sections.append(f"Relevant memories:\n{memories}")

    return "\n\n".join(sections)
```

**关键设计**：section 是否加载取决于真实状态（`.memory/MEMORY.md` 是否存在），不是消息里的关键词。

### get_system_prompt：缓存避免重复拼接

**什么是缓存**：把算过的结果存起来，下次同样的输入直接用存的，不重新算。

```python
_last_context_key = None  # 上次的 context 序列化字符串
_last_prompt = None       # 上次拼好的 system prompt

def get_system_prompt(context: dict) -> str:
    global _last_context_key, _last_prompt
    
    # 把 context 转成字符串作为缓存 key
    key = json.dumps(context, sort_keys=True, ensure_ascii=False, default=str)
    
    if key == _last_context_key and _last_prompt:
        print("[cache hit] system prompt unchanged")
        return _last_prompt  # context 没变，直接用缓存
    
    # context 变了，重新组装
    _last_context_key = key
    _last_prompt = assemble_system_prompt(context)
    print(f"[assembled] sections: identity, tools, workspace...")
    return _last_prompt
```

**为什么用 `json.dumps` 不用 `hash()`**：

```python
# 原因1：字典不能直接 hash
hash({"a": 1})  # TypeError: unhashable type: 'dict'

# 原因2：Python hash() 有进程随机化
hash("hello")  # 每次启动程序值不同，不能做稳定 cache key

# json.dumps 没有这两个问题
json.dumps({"a": 1}, sort_keys=True)  # 永远是 '{"a": 1}'
```

### update_context：从真实状态推导

```python
def update_context(context: dict, messages: list) -> dict:
    memories = ""
    if MEMORY_INDEX.exists():           # 检查文件是否存在
        content = MEMORY_INDEX.read_text().strip()
        if content:
            memories = content
    return {
        "enabled_tools": list(TOOL_HANDLERS.keys()),  # 实际注册的工具
        "workspace": str(WORKDIR),
        "memories": memories,           # 文件内容，空字符串 = 不加载 memory section
    }
```

---

## Agent Loop 的变化

```python
def agent_loop(messages: list, context: dict):
    system = get_system_prompt(context)  # 组装 system prompt
    while True:
        response = client.messages.create(
            model=MODEL, system=system, messages=messages,
            tools=TOOLS, max_tokens=8000)
        
        # ... 执行工具 ...
        
        # 每轮工具执行后重新评估 context
        context = update_context(context, messages)
        system = get_system_prompt(context)  # context 变了就重新组装，没变用缓存
```

每轮工具执行后都重新检查 context，比如这轮写入了新的记忆文件，下一轮 memory section 就会自动加载。

---

## API 级 Prompt Cache（重要扩展概念）

这是代码注释里提到的生产环境优化，非常重要：

**问题**：system prompt 如果有几万字（比如注入了大量代码库），每次 API 请求都让大模型重新读一遍，费用极高且延迟大。

**解决方案**：Anthropic API 支持 Prompt Caching——服务端缓存 system prompt 的静态部分，下次请求如果这部分没变，直接用缓存，大幅降低 token 费用。

**两个必要条件**：

1. **Stable Section Ordering（稳定顺序）**：
```python
# ✅ 正确：顺序固定，API 缓存命中
sections.append(PROMPT_SECTIONS["identity"])   # 永远第一
sections.append(PROMPT_SECTIONS["tools"])       # 永远第二
sections.append(PROMPT_SECTIONS["workspace"])   # 永远第三
# 动态内容放最后

# ❌ 错误：顺序变了，API 缓存失效
sections.append(PROMPT_SECTIONS["tools"])       # 这次工具在前
sections.append(PROMPT_SECTIONS["identity"])    # 身份在后
```

2. **SYSTEM_PROMPT_DYNAMIC_BOUNDARY（动态边界）**：
```
[静态部分：identity + tools + workspace]  ← API 缓存这里
─────────── DYNAMIC BOUNDARY ───────────
[动态部分：当前记忆、当前时间等]         ← 每次可能变化
```

边界前面的大段静态内容保持 100% 相同，稳定命中服务端缓存。动态内容放在边界后面，不影响静态部分的缓存。

---

## 实际运行观察

```
s10 >> read the file README.md
  [assembled] sections: identity, tools, workspace, memory  ← memory 因为有 .memory/MEMORY.md 所以加载了
> read_file (工具执行)
  [cache hit] system prompt unchanged  ← 工具执行后 context 没变，用缓存
  [cache hit] system prompt unchanged

s10 >> what tools do you have
  [cache hit] system prompt unchanged  ← 新问题但 context 没变，还是缓存
```

---

## 遇到的问题 & 解决方式

| 问题 | 原因 | 解决方式 |
|------|------|----------|
| read_file 报 gbk 编码错误 | Windows 默认 GBK，README.md 是 UTF-8 | run_read 加 `encoding="utf-8"` |
| assemble 里判断逻辑是硬编码的 | 教学版简化，加新 section 还是要改函数 | 理解这是教学版局限，生产环境每个 section 自带加载条件 |

---

## 与前置知识的联系

| 前置知识 | 联系 | 区别 |
|----------|------|------|
| s07 Skill Loading | 都是"目录常驻，内容按需加载"的思想 | Skill 加载的是工具结果，System Prompt 组装的是角色设定 |
| s09 Memory | Memory 是 system prompt 的动态内容来源之一 | Memory 管知识积累，System Prompt 管如何呈现这些知识 |
| Python 缓存 | `_last_context_key + _last_prompt` 是最简单的 memoize 实现 | 生产环境用 `functools.lru_cache` 或 `@cache` 装饰器 |

**核心收获**：System Prompt 不是一段话，是一个配置系统。分段设计让每个关注点独立维护，按需加载减少 token 浪费，固定顺序配合 API 缓存降低费用。这三个设计原则在生产环境 Agent 里都是标配。

---

## 面试可能会问

**Q1：为什么要把 system prompt 拆成多个 section？**  
A：三个原因：可维护性（修改一个 section 不影响其他）、可扩展性（新增 section 不改现有逻辑）、按需加载（当前对话用不到的 section 不注入，减少 token 浪费和注意力稀释）。

**Q2：缓存 key 为什么用 json.dumps 而不是 hash()？**  
A：两个原因：字典不能直接 hash（TypeError: unhashable type），Python 的 hash() 有进程随机化（同一个值每次启动 hash 结果不同，无法做稳定的跨调用缓存 key）。json.dumps 序列化结果是确定性的，同样的字典永远产生同样的字符串。

**Q3：为什么静态 section 要保持固定顺序？**  
A：为了命中 Anthropic API 的 Prompt Cache。API 缓存基于前缀匹配——如果每次请求的 system prompt 前半部分完全相同，服务端会缓存这部分的计算结果，下次请求直接复用，大幅降低 token 费用和延迟。顺序变了，前缀就不同了，缓存就失效了。

**Q4：context 为什么基于"真实状态"而不是"消息关键词"？**  
A：稳定性和可靠性。基于关键词猜测容易出错——用户说"我不需要记忆功能"，关键词匹配可能误触发 memory section。基于真实状态（文件是否存在、工具是否注册）是确定性的，不会因为措辞不同而行为不一致。

**Q5：每轮工具执行后为什么要重新 update_context？**  
A：工具执行可能改变真实状态。比如这轮写入了新的 `.memory/MEMORY.md` 文件，下一轮 memory section 就应该加载。如果不重新 update_context，Agent 看不到自己刚刚做的改变，状态不一致。

---

## s01 → s10 进化总结

```
s01：最小 loop
s02：dispatch map，工具可扩展
s03：Permission，三道权限闸门
s04：Hooks，扩展逻辑解耦
s05：TodoWrite，计划驱动
s06：Subagents，上下文隔离
s07：Skill Loading，按需知识注入
s08：Context Compact，三层压缩
s09：Memory，跨会话持久记忆
s10：System Prompt，运行时组装配置系统

核心设计哲学：loop 是稳定核心，每次只加一个机制。
```

---

## 明天计划

- Day 11：s11 Error Recovery，错误恢复机制
- 重点：网络抖动、API 限流、token 超限这些不是 bug 是常态，如何优雅处理
- 对比今天的 reactive_compact（s09 里的应急压缩）和明天系统性的错误恢复