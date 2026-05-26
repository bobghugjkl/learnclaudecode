# Day 8 — s03 Permission + s04 Hooks 学习笔记

**日期**：2026-05-19  
**用时**：约 2.5 小时  
**文件**：`s03_permission/code.py`、`s04_hooks/code.py`

---

## 今天学了什么

### s03 Permission — 三道权限闸门

之前的 Agent 执行任何工具都不做检查，Model 判断失误或被注入恶意 prompt 时会做出破坏性操作。s03 在工具执行前插入三道闸门：

```
工具调用 → 闸门1（deny list）→ 闸门2（规则匹配）→ 闸门3（用户审批）→ 执行
```

**为什么闸门1必须在闸门2前面？**  
闸门1是硬规则，永远不允许，不需要问用户。如果反过来，危险命令会进入"问用户"流程，用户可能被诱导按 y。闸门1在前保证最危险的操作永远无法执行。

#### 三道闸门实现

```python
# 闸门1：硬拒绝列表
DENY_LIST = ["rm -rf /", "sudo", "shutdown", ...]

def check_deny_list(command: str) -> str | None:
    for pattern in DENY_LIST:
        if pattern in command:
            return f"Blocked: '{pattern}'"
    return None

# 闸门2：规则匹配
PERMISSION_RULES = [
    {"tools": ["bash"],
     "check": lambda args: any(kw in args.get("command", "") for kw in ["rm ", "chmod 777"]),
     "message": "Potentially destructive command"},
]

def check_rules(tool_name: str, args: dict) -> str | None:
    for rule in PERMISSION_RULES:
        if tool_name in rule["tools"] and rule["check"](args):
            return rule["message"]
    return None

# 闸门3：用户审批
def ask_user(tool_name, args, reason) -> str:
    print(f"⚠ {reason}")
    choice = input("Allow? [y/N] ").strip().lower()
    return "allow" if choice in ("y", "yes") else "deny"

# 三道闸门串联
def check_permission(block) -> bool:
    if block.name == "bash":
        reason = check_deny_list(block.input.get("command", ""))
        if reason:
            return False          # 闸门1命中，直接拒绝
    reason = check_rules(block.name, block.input)
    if reason:
        decision = ask_user(block.name, block.input, reason)
        if decision == "deny":
            return False          # 用户拒绝
    return True                   # 三道都过了，放行
```

#### loop 里只加一行

```python
if not check_permission(block):
    results.append({"type": "tool_result", "tool_use_id": block.id,
                    "content": "Permission denied."})
    continue  # 跳过执行，但必须返回 tool_result
```

**为什么被拒绝还要 append tool_result？**  
tool_use_id 配对机制要求每个 tool_use 必须有对应的 tool_result，否则 API 报错。返回 "Permission denied." 让 Model 知道发生了什么，可以据此调整策略。

---

### s04 Hooks — 扩展逻辑挂在钩子上

s03 把 `check_permission()` 硬编码在 loop 里。每次加新功能（日志、通知、自动 git）都要改 loop，loop 变成垃圾桶。

s04 的解法：loop 里只写 `trigger_hooks()`，具体逻辑注册到 hooks 上，loop 永远不用改。

#### Hooks 系统三个组成部分

**1. HOOKS 字典——初始空列表**

```python
HOOKS = {
    "UserPromptSubmit": [],  # 用户输入后、进入LLM前
    "PreToolUse": [],        # 工具执行前
    "PostToolUse": [],       # 工具执行后
    "Stop": [],              # 循环退出前
}
```

**2. register_hook——往列表里加函数**

```python
def register_hook(event: str, callback):
    HOOKS[event].append(callback)

# 注册之后 HOOKS 变成：
# "PreToolUse": [permission_hook, log_hook]
```

**3. trigger_hooks——挨个调用，非None就停**

```python
def trigger_hooks(event: str, *args):
    for callback in HOOKS[event]:
        result = callback(*args)
        if result is not None:  # 有hook说"停"，立刻返回
            return result
    return None  # 所有hook都放行
```

`*args` 把后面的参数打包传下去，trigger_hooks 不需要知道每个 hook 需要几个参数。

#### 四个事件，四次调用

```python
# 用户输入后
trigger_hooks("UserPromptSubmit", query)        → [context_inject_hook]

# 工具执行前
blocked = trigger_hooks("PreToolUse", block)    → [permission_hook, log_hook]
if blocked: continue

# 执行工具
output = handler(**block.input)

# 工具执行后
trigger_hooks("PostToolUse", block, output)     → [large_output_hook]

# 循环退出前
force = trigger_hooks("Stop", messages)         → [summary_hook]
if force: continue  # hook可以阻止退出，强制续跑
```

**关键：事件名不同，查的列表不同，跑的函数不同。** `trigger_hooks` 函数本身只有一个，通过事件名查 HOOKS 字典决定跑哪些函数。

---

## s03 → s04 进化

```
s03：check_permission() 硬编码在 loop 里
     加新功能 → 改 loop

s04：trigger_hooks() 在 loop 里，逻辑在 hook 回调里
     加新功能 → register_hook()，loop 不动
```

和 s02 dispatch map 思路完全一样：**loop 是稳定核心，扩展挂在外面。**

---

## 遇到的问题 & 解决方式

| 问题 | 原因 | 解决方式 |
|------|------|----------|
| 权限检查没触发 | Model 在 Windows 用 Get-ChildItem 而非 rm，字符串匹配没命中 | 基于字符串匹配的权限检查很脆弱，生产环境需要更严格的方案 |
| UnicodeDecodeError gbk | subprocess 默认 GBK，输出含 UTF-8 字符 | 加 `encoding="utf-8", errors="replace"` |
| NoneType + str 报错 | capture_output 某些情况 stdout 是 None | `(r.stdout or "") + (r.stderr or "")` |

---

## 与前置知识的联系

| 前置知识 | 联系 | 区别 |
|----------|------|------|
| s02 dispatch map | 都是"注册+分发"模式，loop 不动 | dispatch map 按工具名分发，hooks 按事件名分发 |
| Day 3 数据结构约束 | 都是在代码层面约束行为 | Permission 约束工具执行，Todo 约束任务顺序 |
| callback/一等公民 | 函数存进字典，按需调用 | 和 TOOL_HANDLERS 完全一样的模式 |

---

## 面试可能会问

**Q1：三道权限闸门为什么要按这个顺序？**  
A：闸门1是硬规则永远拒绝，不需要问用户，必须最先执行防止被绕过。闸门2+3是软规则，取决于上下文，需要用户判断。如果反过来，危险命令可能进入"问用户"流程被误放行。

**Q2：被权限拒绝为什么还要返回 tool_result？**  
A：Anthropic API 要求每个 tool_use 必须有对应 tool_result，通过 tool_use_id 配对。如果直接跳过，API 会报错。返回 "Permission denied." 让 Model 收到明确反馈，可以调整策略。

**Q3：Hooks 和直接在 loop 里写判断有什么区别？**  
A：开闭原则。直接写在 loop 里每次加功能都要修改 loop，耦合度高。Hooks 把扩展逻辑解耦到外面，loop 只调用 trigger_hooks()，新增功能只需 register_hook()，loop 永远不变。和 s02 dispatch map 是同一个思路。

**Q4：trigger_hooks 里为什么 result 非 None 就停止？**  
A：约定俗成：hook 返回 None 表示"放行，继续下一个"，返回非 None 表示"拦截，停止"。PreToolUse 的非 None 返回值会阻止工具执行，Stop 的非 None 返回值会阻止循环退出。这样多个 hook 可以串联，任意一个说"停"整个链就停。

**Q5：基于字符串匹配的权限检查有什么问题？**  
A：非常脆弱，命令变体和 shell 展开可以绕过。比如 `rm -rf /` 在 deny list 里，但 `rm  -rf /`（多一个空格）、`r\m -rf /`、`$(echo rm) -rf /` 都能绕过。生产环境需要解析命令的 AST 或使用沙箱隔离，不能依赖简单字符串匹配。

---

## s01 → s08 进化总结

```
s01：最小 loop
s02：dispatch map，工具可扩展
s03：Permission，工具执行前三道闸门
s04：Hooks，扩展逻辑解耦到钩子
s05：TodoWrite，计划驱动
s06：Subagents，上下文隔离
s07：Skills，按需知识注入
s08：Context Compact，三层压缩

核心设计哲学：loop 是稳定核心，所有扩展挂在外面。
```

---

## 明天计划

- Day 9：不看代码，从零实现带权限+hooks的 Agent
- 重点检验：register_hook / trigger_hooks 能不能自己写出来
- 三道闸门逻辑能不能不看代码推导出来