# Day 5 — s05 Skills / 按需知识加载 学习笔记

**日期**：2026-05-16  
**用时**：约 2 小时  
**文件**：`agents/s05_skill_loading.py`

---

## 今天学了什么

### 核心概念

知识不要全塞进 system prompt，按需通过 tool_result 注入。

**两层架构**：
- Layer 1（便宜）：system prompt 只放技能目录，几十 token
- Layer 2（按需）：Agent 需要时调 `load_skill`，完整内容作为 tool_result 注入

```
system prompt：
  Skills available:
    - python_style: Python代码风格规范    ← 只有名字和描述
    - fastapi: FastAPI最佳实践
    - brake_pad: 制动片磨损检测标准

Agent 需要时：
  load_skill("python_style") → 返回完整500字规范内容
```

### 完整流程

```
启动 → 扫描所有 SKILL.md → 存进字典
↓
system prompt 只放目录（几十 token）
↓
Agent 判断需要某个技能 → 调 load_skill 工具
↓
完整内容作为 tool_result 注入 context
↓
Agent 拿到知识，开始执行任务
```

### SKILL.md 文件格式

```markdown
---
name: python_style
description: Python代码风格与最佳实践规范
tags: python, coding
---

# Python 代码规范
（正文内容）
```

`---` 之间是 YAML frontmatter（元数据），之后是正文。SkillLoader 用正则把两部分拆开，frontmatter 放 Layer 1，正文放 Layer 2。

### SkillLoader 工作原理

```python
class SkillLoader:
    def _load_all(self):
        # 扫描所有 SKILL.md，存进字典
        for f in sorted(self.skills_dir.rglob("SKILL.md")):
            text = f.read_text(encoding="utf-8")
            meta, body = self._parse_frontmatter(text)
            name = meta.get("name")
            self.skills[name] = {"meta": meta, "body": body}

    def get_descriptions(self) -> str:
        # Layer 1：只返回名字和描述，注入 system prompt
        lines = [f"  - {name}: {skill['meta']['description']}"
                 for name, skill in self.skills.items()]
        return "\n".join(lines)

    def get_content(self, name: str) -> str:
        # Layer 2：返回完整正文，作为 tool_result
        skill = self.skills.get(name)
        return f"<skill name=\"{name}\">\n{skill['body']}\n</skill>"
```

### 与之前代码的四个变化

| 变化 | 之前 | s05 |
|------|------|-----|
| 配置 | 硬编码 MODEL | 从 .env 读，不改代码换模型 |
| system prompt | 无 | 动态注入技能目录 |
| TOOL_HANDLERS | 直接放函数 | lambda 手动映射参数，更灵活 |
| agent_loop | 接收字符串，内部建 messages | 接收 messages 列表，支持多轮对话 |

### lambda 写法的原因

```python
# 之前
"read_file": read_file

# s05
"read_file": lambda **kw: run_read(kw["path"], kw.get("limit"))
```

因为 `run_read` 有可选参数 `limit`，直接放函数名无法处理可选参数，用 lambda 手动映射更灵活。

### 多轮对话支持

```python
history = []
while True:
    query = input("s05 >> ")
    history.append({"role": "user", "content": query})
    agent_loop(history)  # 每次传完整历史
```

`history` 在外部维护，每次对话都带着之前的记录，Agent 能记住上下文。

---

## 遇到的问题 & 解决方式

| 问题 | 原因 | 解决方式 |
|------|------|----------|
| UnicodeDecodeError: gbk | Windows 默认 GBK 编码读文件，SKILL.md 是 UTF-8 | `f.read_text(encoding="utf-8")` |
| SKILLS_DIR 路径不对 | 在 agents/ 目录跑脚本，skills 在 try/ 下 | 用绝对路径或 `Path(__file__).parent.parent / "try/skills"` |

---

## 与前置知识的联系

| 前置知识 | 联系 | 区别 |
|----------|------|------|
| Week1 RAG（向量检索） | 都是按需获取知识 | RAG 用向量相似度检索，Skill Loading 按名字精确获取；RAG 适合大量非结构化文档，Skill 适合少量结构化领域知识 |
| Day 4 Subagent | 都是"按需"的思想 | Subagent 按需开新 context，Skill 按需注入知识 |
| FastAPI .env 配置 | 都从环境变量读配置 | 一样的模式，`os.getenv()` |

**核心收获**：System prompt 不是越长越好，注意力是稀缺资源。知识按需注入，既省 token 又保持 Model 注意力集中。这是生产环境 Agent 的标准做法。

---

## 面试可能会问

**Q1：Skill Loading 和 RAG 有什么区别，分别适合什么场景？**  
A：RAG 用向量相似度检索，适合大量非结构化文档（比如公司知识库、文档库），用户不知道要查哪篇。Skill Loading 按名字精确获取，适合少量结构化领域知识（比如代码规范、检测流程），Agent 能明确判断需要哪个技能。两者可以结合：Skill 存固定知识，RAG 检索动态文档。

**Q2：为什么不把所有知识都塞进 system prompt？**  
A：两个原因：第一，token 浪费，每次调用都要带上所有知识，不管用不用得到；第二，注意力稀释，context 越长 Model 对关键信息的注意力越分散，超长 system prompt 会让 Model 忽略中间内容。按需加载只在需要时注入，token 少、注意力集中。

**Q3：YAML frontmatter 是什么，为什么用它？**  
A：YAML frontmatter 是文件头部 `---` 之间的元数据，常见于 Markdown 文件。用它的原因是把元数据（名字、描述、标签）和正文内容分开，SkillLoader 解析时 frontmatter 用于 Layer 1 目录，正文用于 Layer 2 内容注入，结构清晰。

**Q4：如果 Agent 调用了一个不存在的 skill 会怎样？**  
A：`get_content()` 里有防御：
```python
if not skill:
    return f"Error: Unknown skill '{name}'. Available: {', '.join(self.skills.keys())}"
```
返回错误信息给 Model，Model 能看到有哪些可用技能，会重新选择正确的技能名。

**Q5：这里的多轮对话是怎么实现的？**  
A：`history` 列表在 agent_loop 外部维护，每次用户输入后 append 进去，调用 agent_loop 时把完整 history 传进去。agent_loop 结束后 history 里已经包含了这轮的 assistant 回复，下次调用自动带上。本质是手动管理 messages 列表。

---

## s01 → s05 进化总结

```
s01：最小 loop，一个工具
s02：dispatch map，多工具可扩展
s03：TodoManager，计划能力
s04：Subagents，上下文隔离
s05：Skill Loading，按需知识注入，system prompt 保持精简

每次只加一个机制，loop 核心始终不变。
```

---

## 明天计划

- s06 Context Compact：上下文压缩
- 重点：messages 越来越长怎么办，三层压缩策略
- 对比今天的 Skill Loading（控制注入量）和明天的压缩（处理已有内容）