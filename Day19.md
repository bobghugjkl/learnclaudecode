# Day 20 — s19 MCP Plugin 完整学习笔记

> 学习日期：2026-05-26
> 项目：shareAI-lab/learn-claude-code
> 本节文件：`s19_mcp_plugin/code.py`

---

## 一、今天学了什么

**核心主题：给 Agent 装插件系统——外部工具通过标准协议接入，Agent 不需要知道工具是谁写的。**

s01-s18 的所有工具都是手写的。s19 解决"如何接入外部服务"的问题：只要外部服务实现了 MCP 协议，Agent 就能自动发现和调用它的工具。

---

## 二、为什么需要 MCP

**问题：** 公司有 Jira、Notion、部署系统，都想让 Agent 调用。

**笨方法：** 每个服务手写一套工具代码，还要处理不同语言（Java/Go/Node.js）的调用问题。

**MCP 方法：** 外部服务实现标准协议，Agent 连上去自动发现工具，直接调用。

类比：USB 接口——不管是键盘、鼠标还是U盘，只要实现了 USB 协议，插上去就能用。

---

## 三、核心概念

| 概念 | 作用 |
|------|------|
| MCPClient | Agent 端的客户端，连接 server、发现工具、调用工具 |
| MCP Server | 外部服务，提供工具列表和工具执行 |
| assemble_tool_pool | 把内置工具和 MCP 工具合并成一个工具池 |
| `mcp__server__tool` 命名 | 避免不同 server 的工具名冲突 |

---

## 四、MCPClient 类详解

```python
class MCPClient:
    def __init__(self, name: str):
        self.name = name
        self.tools: list[dict] = []       # 工具描述，发给 LLM 看
        self._handlers: dict[str, callable] = {}  # 工具执行函数，Agent 调用

    def register(self, tool_defs, handlers):
        """模拟 tools/list 发现"""
        self.tools = tool_defs
        self._handlers = handlers

    def call_tool(self, tool_name: str, args: dict) -> str:
        """模拟 tools/call 执行"""
        handler = self._handlers.get(tool_name)
        if not handler:
            return f"MCP error: unknown tool '{tool_name}'"
        return handler(**args)
```

**`tools` vs `_handlers` 的区别：**
- `tools` → 工具的**描述信息**（名字、参数、说明），LLM 看，知道有哪些工具
- `_handlers` → 工具的**执行函数**，Agent 调用时真正干活

和 s02 dispatch map 同样的思路：
```python
# s02
TOOL_HANDLERS = {"bash": run_bash, "read_file": run_read}

# s19
self._handlers = {"search": lambda query: ..., "get_version": lambda: ...}
```

---

## 五、工具名规范化

```python
_DISALLOWED_CHARS = re.compile(r'[^a-zA-Z0-9_-]')

def normalize_mcp_name(name: str) -> str:
    return _DISALLOWED_CHARS.sub('_', name)
```

把所有非字母数字的字符替换成 `_`：
```
my-docs.server → my_docs_server
```

**为什么要规范化？**
- 工具名传给 LLM，特殊字符可能导致 JSON 解析出错
- 和 s18 的 `validate_worktree_name` 同样的安全思路——输入不可信，先规范化

---

## 六、工具前缀：防止冲突

工具名格式：`mcp__{server}__{tool}`

```
docs server 的 search   → mcp__docs__search
deploy server 的 search → mcp__deploy__search
```

两个 server 都有 `search` 工具也不冲突，因为前缀不同。

---

## 七、connect_mcp 详解

```python
def connect_mcp(name: str) -> str:
    # 防止重复连接
    if name in mcp_clients:
        return f"MCP server '{name}' already connected"

    # 查找 server
    factory = MOCK_SERVERS.get(name)
    if not factory:
        return f"Unknown server '{name}'. Available: {available}"

    # 连接并注册工具
    mcp_client = factory()          # 创建 MCPClient，内部 register 工具
    mcp_clients[name] = mcp_client  # 存到全局字典

    # 返回发现的工具列表
    tool_names = [t["name"] for t in mcp_client.tools]
    return f"Connected to '{name}'. Discovered {len(mcp_client.tools)} tools: ..."
```

---

## 八、assemble_tool_pool：动态组装工具池

```python
def assemble_tool_pool() -> tuple[list[dict], dict]:
    tools = list(BUILTIN_TOOLS)      # 先放内置工具
    handlers = dict(BUILTIN_HANDLERS)
    for server_name, mcp_client in mcp_clients.items():
        safe_server = normalize_mcp_name(server_name)
        for tool_def in mcp_client.tools:
            safe_tool = normalize_mcp_name(tool_def["name"])
            prefixed = f"mcp__{safe_server}__{safe_tool}"  # 加前缀
            tools.append(...)          # 加工具描述
            handlers[prefixed] = (
                lambda *, c=mcp_client, t=tool_def["name"], **kw:
                    c.call_tool(t, kw))  # 加执行函数
    return tools, handlers
```

**连接前：**
```
tools = [bash, read_file, write_file, ...]
```

**connect_mcp("docs") 之后：**
```
tools = [bash, read_file, write_file, ..., mcp__docs__search, mcp__docs__get_version]
```

---

## 九、agent_loop 里的重建逻辑

```python
def agent_loop(messages, context):
    tools, handlers = assemble_tool_pool()  # 循环开始时构建一次
    system = assemble_system_prompt(context)

    while True:
        response = client.messages.create(..., tools=tools)
        # ... 工具执行 ...

        # 检测到 connect_mcp 调用，立刻重建工具池
        if any(b.name == "connect_mcp" for b in response.content
               if b.type == "tool_use"):
            tools, handlers = assemble_tool_pool()  # 重建
            system = assemble_system_prompt(context)
```

**为什么要重建？**

循环开头构建工具池时，`mcp_clients` 是空的。`connect_mcp` 调用之后 `mcp_clients` 才有内容，但 `tools` 变量还是旧的。必须重建，LLM 下一轮才能看到新工具。

**和 s10 System Prompt 缓存对比：**

| | s10 | s19 |
|---|---|---|
| 缓存 | 有，没变就不重新生成 | 去掉了 |
| 原因 | system prompt 变化不频繁 | 工具池随时可能变化，缓存会导致 LLM 看不到新工具 |

---

## 十、完整流程

```
1. 启动时：
   tools = [bash, read_file, write_file, ...]  ← 只有内置工具
   LLM 不知道有 mcp__docs__search

2. 用户输入："连接 docs server 并搜索"
   LLM → 调用 connect_mcp("docs")
     → mcp_clients["docs"] = MCPClient（有 search、get_version）
     → 检测到 connect_mcp → 重建工具池
   tools = [bash, ..., mcp__docs__search, mcp__docs__get_version]

3. LLM 下一轮看到新工具
   → 调用 mcp__docs__search(query="agent architecture")
   → MCPClient.call_tool("search", {"query": "..."})
   → 返回搜索结果
```

---

## 十一、实际运行结果

```
s19 >> Connect to the docs MCP server and search for "agent architecture"
> connect_mcp
  [mcp] connected: docs → ['search', 'get_version']
> mcp__docs__search                    ← 带前缀的工具名
[docs] Found 3 results for 'agent architecture'

# 第二次：已连过，直接调工具
s19 >> Connect to the docs MCP server and search for "agent architecture"
> mcp__docs__search                    ← 跳过 connect_mcp，直接调
[docs] Found 3 results for 'agent architecture'
```

---

## 十二、教学版 vs 真实 MCP

| | 教学版 | 真实 CC |
|---|---|---|
| 通信方式 | Python 函数直接调用（mock） | stdio JSON-RPC 子进程通信 |
| 支持 transport | 1种（mock） | 6种（stdio/sse/http/ws/sdk/sse-ide） |
| 认证 | 无 | OAuth 2.0 + PKCE |
| 工具权限 | 文本标注 (readOnly)/(destructive) | 结构化 annotations，权限系统拦截 |
| 配置来源 | 直接传 server name | 多层优先级配置合并 |

---

## 十三、知识串联

| 机制 | 来自 | s19 的体现 |
|------|------|-----------|
| dispatch map | s02 Tool Use | `_handlers` 字典，工具名→执行函数 |
| 名称安全校验 | s18 validate_worktree_name | normalize_mcp_name 规范化特殊字符 |
| 工具池动态更新 | s14 cron（动态注入消息） | connect_mcp 后重建 tools+handlers |
| System Prompt 缓存 | s10 | s19 去掉缓存，工具池变化时必须重建 |

---

## 十四、面试题

**Q1：MCP 解决了什么问题？**

解决了 Agent 接入外部服务需要手写工具代码的问题。只要外部服务实现 MCP 协议（提供 `tools/list` 和 `tools/call`），Agent 就能自动发现和调用，不管服务用什么语言写的。

**Q2：为什么工具名要加 `mcp__server__tool` 前缀？**

防止不同 server 的工具名冲突。两个 server 都有 `search` 工具，加前缀后变成 `mcp__docs__search` 和 `mcp__deploy__search`，handlers 字典里不会互相覆盖。

**Q3：为什么 connect_mcp 之后要立刻重建工具池，而不是等下一轮循环？**

`agent_loop` 开始时构建了工具池，此时 `mcp_clients` 是空的。connect_mcp 调用后 `mcp_clients` 有了新 server，但当前循环的 `tools` 变量还是旧的。如果不立刻重建，LLM 下一个 turn 仍然看不到新工具，无法调用。

**Q4：`self.tools` 和 `self._handlers` 为什么要分开存？**

`tools` 是工具的描述信息，传给 LLM 让它知道有哪些工具可以调。`_handlers` 是真正执行的函数，Agent 调用工具时用。两者职责不同——一个面向 LLM，一个面向 Agent 执行逻辑。这和 s02 的 TOOLS 列表和 TOOL_HANDLERS 字典分开存是同样的设计。

---

## 十五、下一步：Day 21 — s20 综合收尾

s20 是最终章——把前19章的所有机制合回一个完整 harness，然后和 YOLOv8 制动片检测项目结合，做成完整的制动片检测 Agent Harness，写进简历。