# Day 9 — s09 Memory / 跨会话记忆系统 学习笔记

**日期**：2026-05-20  
**用时**：约 2.5 小时  
**文件**：`s09_memory/code.py`

---

## 核心问题

s08 的 auto_compact 会把对话压缩成摘要，但压缩有损：

```
原始对话："用 tab 不用空格，这是我们团队的规范"
压缩后：  "用户有代码风格偏好"
```

细节丢了。而且新开一个会话，连摘要也没了，Agent 完全失忆。

**s09 的解法**：在压缩之外，单独维护一个**不参与压缩的存储层**——`.memory/` 目录，每个记忆一个 `.md` 文件，跨会话永久保留。

---

## 整体架构

```
.memory/
  MEMORY.md              ← 索引文件，一行一个记忆的名字和描述
  user-preference-tabs.md ← 具体记忆文件
  project-auth-rewrite.md
  feedback-no-mock-db.md
```

每个记忆文件格式：

```markdown
---
name: user-preference-tabs
description: Prefers tabs over spaces for indentation
type: user
---

The user prefers using **tabs** for indentation, not spaces.
**Why:** Consistency with existing codebase conventions.
**How to apply:** Always use tabs when writing or editing files.
```

`---` 之间是 YAML frontmatter（元数据），之后是正文内容。和 s07 Skill Loading 的 SKILL.md 格式完全一样。

四种记忆类型：

| 类型 | 存什么 | 例子 |
|------|--------|------|
| user | 用户偏好 | "用 tab 不用空格" |
| feedback | 行为指导 | "别 mock 数据库" |
| project | 项目背景 | "auth 重写是合规驱动的" |
| reference | 资源指针 | "pipeline bug 在 Linear INGEST-123" |

---

## 完整流程

```
每轮开始
    ↓
① 加载记忆索引注入 system prompt（目录常驻）
② select_relevant_memories → 选出相关记忆文件
③ 读取选中文件内容，注入 system prompt
    ↓
④ 压缩管线（s08继承）
    ↓
⑤ 调用 LLM
    ↓
⑥ 执行工具（循环）
    ↓
stop_reason != "tool_use"
    ↓
⑦ extract_memories(pre_compress) → 提取新记忆写入 .memory/
⑧ consolidate_memories() → 文件数 >= 10 时去重合并
```

关键细节：**提取记忆用的是压缩前的快照**（`pre_compress`），不是压缩后的 messages。因为压缩会丢细节，用压缩前的原始内容提取，记忆才完整。

---

## 核心代码解析

### 1. agent_loop 里的变化

```python
def agent_loop(messages: list):
    while True:
        # ① 重建 system + 注入相关记忆
        system = build_system()
        memories_content = load_memories(messages)
        if memories_content:
            system += "\n\n" + memories_content

        # ② 压缩前先存快照（提取记忆用）
        pre_compress = [m if isinstance(m, dict) else ... for m in messages]

        # ③ s08 压缩管线
        messages[:] = tool_result_budget(messages)
        messages[:] = snip_compact(messages)
        messages[:] = micro_compact(messages)
        if estimate_size(messages) > CONTEXT_LIMIT:
            messages[:] = compact_history(messages)

        # ④ 调用 LLM
        response = client.messages.create(...)
        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason != "tool_use":
            # ⑤ 每轮结束后提取记忆
            extract_memories(pre_compress)  # 用快照！
            consolidate_memories()
            return

        # 执行工具...
```

### 2. 记忆加载：两层注入

**Layer 1：索引常驻 system prompt**

```python
def build_system() -> str:
    memory_index = read_memory_index()  # 读 MEMORY.md
    system = f"You are a coding agent...\n\nMemory index:\n{memory_index}"
    return system
```

MEMORY.md 内容：
```
- [user-preference-tabs](user-preference-tabs.md) — Prefers tabs over spaces
- [project-auth](project-auth.md) — Auth rewrite is compliance-driven
```

Agent 始终知道有哪些记忆可以参考。

**Layer 2：相关记忆按需注入**

```python
def load_memories(messages: list) -> str:
    selected_files = select_relevant_memories(messages)  # 选出相关文件
    if not selected_files:
        return ""
    parts = ["<relevant_memories>"]
    for filename in selected_files:
        content = read_memory_file(filename)  # 读完整内容
        if content:
            parts.append(content)
    parts.append("</relevant_memories>")
    return "\n\n".join(parts)
```

### 3. 相关记忆选择：LLM side-query

```python
def select_relevant_memories(messages, max_items=5):
    files = list_memory_files()
    if not files:
        return []

    # 收集最近3条用户消息作为上下文
    recent = ...  # 最近对话文本

    # 把记忆目录发给 LLM，让它选相关的
    catalog = "\n".join(f"{i}: {f['name']} — {f['description']}"
                        for i, f in enumerate(files))

    prompt = (
        "Given the recent conversation and the memory catalog below, "
        "select the indices of memories that are potentially useful. "
        "When in doubt, include the memory. "
        "Return ONLY a JSON array of integers, e.g. [0, 3].\n\n"
        f"Recent conversation:\n{recent}\n\n"
        f"Memory catalog:\n{catalog}"
    )

    response = client.messages.create(model=MODEL,
        messages=[{"role": "user", "content": prompt}], max_tokens=200)

    # 解析 JSON 数组
    text = next((b.text for b in response.content if hasattr(b, "text")), "")
    indices = json.loads(re.search(r'\[.*?\]', text).group())
    return [files[i]["filename"] for i in indices if 0 <= i < len(files)]
```

失败时降级到关键词匹配：

```python
# Fallback: 关键词匹配 name + description
keywords = [w.lower() for w in recent.split() if len(w) > 3]
for f in files:
    text = f"{f['name']} {f['description']}".lower()
    if any(kw in text for kw in keywords):
        selected.append(f["filename"])
```

### 4. 记忆提取：对话结束后自动运行

```python
def extract_memories(messages: list):
    # 取最近10条对话
    dialogue = format_recent_messages(messages[-10:])

    # 已有记忆清单（防止重复）
    existing = "\n".join(f"- {m['name']}: {m['description']}"
                         for m in list_memory_files())

    prompt = (
        "Extract user preferences, constraints, or project facts.\n"
        "Return JSON array: [{name, type, description, body}].\n"
        "If nothing new or already covered, return [].\n\n"
        f"Existing memories:\n{existing}\n\n"
        f"Dialogue:\n{dialogue[:4000]}"
    )

    response = client.messages.create(...)
    text = next((b.text for b in response.content if hasattr(b, "text")), "")

    items = json.loads(re.search(r'\[.*\]', text, re.DOTALL).group())
    for mem in items:
        write_memory_file(mem["name"], mem["type"],
                          mem["description"], mem["body"])
```

### 5. 写入记忆文件

```python
def write_memory_file(name, mem_type, description, body):
    slug = name.lower().replace(" ", "-")  # "user preference tabs" → "user-preference-tabs"
    filepath = MEMORY_DIR / f"{slug}.md"
    filepath.write_text(
        f"---\nname: {name}\ndescription: {description}\ntype: {mem_type}\n---\n\n{body}\n"
    )
    _rebuild_index()  # 自动重建 MEMORY.md 索引
```

`_rebuild_index()` 扫描所有 `.md` 文件，重建 MEMORY.md：

```python
def _rebuild_index():
    lines = []
    for f in sorted(MEMORY_DIR.glob("*.md")):
        if f.name == "MEMORY.md":
            continue
        meta, body = _parse_frontmatter(f.read_text())
        name = meta.get("name", f.stem)
        desc = meta.get("description", "")
        lines.append(f"- [{name}]({f.name}) — {desc}")
    MEMORY_INDEX.write_text("\n".join(lines))
```

---

## s09 新增的压缩机制

s09 在 s08 基础上增加了两个：

**tool_result_budget**：单个工具输出太大（>30000字符）时，写到磁盘，messages 里只保留路径和预览：

```python
def persist_large(tid, out):
    p = TOOL_RESULTS_DIR / f"{tid}.txt"
    p.write_text(out)
    return f"<persisted-output>\nFull: {p}\nPreview:\n{out[:2000]}\n</persisted-output>"
```

**reactive_compact**：API 直接报 `prompt_too_long` 时，紧急压缩再重试：

```python
except Exception as e:
    if "prompt_too_long" in str(e).lower() and reactive_retries < 1:
        messages[:] = reactive_compact(messages)
        reactive_retries += 1
        continue
```

---

## 遇到的问题 & 解决方式

| 问题 | 原因 | 解决方式 |
|------|------|----------|
| `ThinkingBlock has no attribute 'text'` | DeepSeek 思维链模式下 response.content[0] 是 ThinkingBlock，没有 .text | 改用 `next((b.text for b in response.content if hasattr(b, "text")), "")` |
| `.memory/` 目录为空 | extract_memories 报错被 `except: pass` 吞掉了 | 改为 `except Exception as e: print(e)` 才发现错误 |
| 记忆加载不生效 | select_relevant_memories 的 prompt 用了"clearly relevant"，LLM 选择太保守 | 改为"potentially useful"+"when in doubt, include" |
| Model 自创 update_memory 工具 | system prompt 里没有明确告诉 Model 记忆系统的存储方式 | 记忆提取由 extract_memories 在后台自动完成，不需要 Model 主动调工具 |

---

## 与前置知识的联系

| 前置知识 | 联系 | 区别 |
|----------|------|------|
| s07 Skill Loading | 都是两层注入：目录在 system prompt，内容按需加载 | Skill 是静态知识（手动写的），Memory 是动态积累（对话中自动提取） |
| s08 Context Compact | s09 继承了全部压缩逻辑 | s09 在压缩外加了一层不丢细节的持久存储 |
| LangGraph Memory（Week1） | 都是持久化 Agent 状态 | LangGraph 存完整 state，Memory 存精炼的知识片段 |
| RAG | 都是按需检索相关内容注入 context | RAG 用向量相似度，Memory 用 LLM side-query 选择 |

**核心收获**：记忆系统 = Skill Loading 的动态版。Skill 是你手动写进去的知识，Memory 是 Agent 从对话里自动学到的知识，两者加载机制完全一样（索引 + 按需注入），只是来源不同。

---

## 面试可能会问

**Q1：为什么用文件存记忆而不是数据库？**  
A：文件系统对 Agent 来说天然可读可写——Agent 本身就有 read_file/write_file 工具，不需要额外的数据库 SDK。Markdown + YAML frontmatter 人类可读，方便调试和手动编辑。对于记忆量不大的场景（几百条），文件系统完全够用。

**Q2：为什么提取记忆用压缩前的快照？**  
A：压缩会丢细节。"用 tab 不用空格"可能被压缩成"用户有代码风格偏好"。用压缩前的原始对话提取，细节还在，存进记忆的信息才完整。这是 s09 设计里最精妙的一个细节。

**Q3：记忆选择为什么用 LLM 而不是向量检索？**  
A：记忆数量少（通常几十条），LLM 直接看名字和描述就能判断相关性，不需要 embedding。而且 LLM 能理解语义相关性（"写代码"和"tab偏好"相关），向量相似度不一定能捕捉到这种关联。失败时降级到关键词匹配做兜底。

**Q4：consolidate_memories 是干什么的？**  
A：记忆文件会积累，可能出现重复、矛盾、过时的内容。文件数达到阈值（10个）时触发整理，让 LLM 去重、合并矛盾、淘汰过时记忆，保持记忆库干净。CC 里叫 Dream，有四层门控（时间/扫描节流/会话数/文件锁），教学版简化为文件数阈值。

**Q5：Memory 和 Session Memory 有什么区别？**  
A：Memory（这里学的）是跨会话的长期记忆，存在 `.memory/` 目录，新开会话也能用。Session Memory 是单会话内的连续性保障，compact 时保留当前会话的关键上下文，会话结束就没了。两者配合：Memory 管长期知识，Session Memory 管当前会话的压缩续接。

---

## s01 → s09 进化总结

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

核心设计哲学：loop 是稳定核心，每次只加一个机制。
```

---

## 明天计划

- Day 10：s10 System Prompt，运行时动态拼装 system prompt
- 重点：为什么 system prompt 不应该是硬编码的字符串
- 对比今天的 Memory（动态内容）和明天的 System Prompt（动态结构）