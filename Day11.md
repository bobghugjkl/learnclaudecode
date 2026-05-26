# Day 11 — s11 Error Recovery 完整学习笔记

> 学习日期：2026-05-22
> 项目：shareAI-lab/learn-claude-code
> 本节文件：`s11_error_recovery/code.py`

---

## 一、今天学了什么

**核心主题：Agent 跑着跑着报错了，怎么办？**

之前的 Agent（s10）没有任何错误处理——一碰到异常就直接崩溃。生产环境中 API 错误是常态，所以 s11 的任务是：**让 Agent 遇到错误时能自动恢复，而不是崩溃。**

---

## 二、今天遇到的问题和理解过程

### 问题1：搞不清楚"context太长"和"429限流"有什么区别

**当时的困惑：** 感觉都是"大模型运行过程中的错误"，说不清楚区别。

**引导后的理解：**
- `context 太长` → 问题出在**你这边**，你发给 API 的内容太多了，换掉内容就能解决
- `429 限流` → 问题出在**服务器那边**，你的内容没问题，只是请求太频繁，等一等就能解决

**本质区别：错误来源不同。** 一个是"输入有问题"，一个是"时机不对"。

---

### 问题2：看不懂 `with_retry` 函数

**当时的困惑：** 整个函数完全不知道在干什么。

**引导过程：**

1. 先从生活类比入手：用手机叫外卖，点击下单网络超时了，你会怎么做？
   - → 有限度地重试，不会无限重试
   - → 等几秒再试，不会立刻重试
   - → 每次等的时间越来越长

2. 这就是 `with_retry` 的三个核心设计：
   - `for attempt in range(MAX_RETRIES)` → 最多重试N次
   - `time.sleep(delay)` → 每次重试前等待
   - `2 ** attempt` → 等待时间指数增长

3. 为什么用 `for` 而不是 `while True`：`while True` 会永远重试，`for` 有上限。

---

### 问题3：不知道怎么判断错误类型

**当时的困惑：** 拿到一个异常 `e`，不知道怎么判断它是429还是529。

**关键知识点：**
```python
name = type(e).__name__  # 获取异常类的名字，比如 "RateLimitError"
msg = str(e).lower()     # 把错误信息转成小写字符串
```

`lower()` 的作用：把字符串全部转成小写，这样不管错误信息是大写还是小写都能匹配到。

然后用 `in` 检查字符串是否包含关键词：
```python
if "ratelimit" in name.lower() or "429" in msg:  # 是429
if "overloaded" in name.lower() or "529" in msg:  # 是529
```

---

### 问题4：搞不清楚 FALLBACK_MODEL 是什么

**当时的困惑：** `state.current_model = FALLBACK_MODEL` 感觉还是原来的模型。

**理解后：** `PRIMARY_MODEL` 和 `FALLBACK_MODEL` 是两个**不同的**模型：
- `PRIMARY_MODEL` = 主力模型（比如 `deepseek-chat`）
- `FALLBACK_MODEL` = 备用的更小模型（比如 `deepseek-chat-lite`）

连续3次529过载时，切换到备用模型继续跑，而不是崩溃。

---

### 运行结果

```
s11 >> 列出当前目录下的所有文件
  [assembled] sections: identity, tools, workspace, memory
> bash
'ls' 不是内部或外部命令...   ← Agent 用了 Linux 命令，Windows 不认识
  [cache hit] system prompt unchanged
> bash
驱动器 E 中的卷是 新加卷...  ← Agent 自己纠错，换成了 dir 命令
```

**观察到的现象：** Agent 第一次用了 `ls`（Linux命令），Windows报错，Agent 自动纠错换成了 `dir`，成功输出了目录列表。这说明正常路径没有被破坏，错误恢复机制也没有影响正常功能。

---

## 三、三条恢复路径详解

### 路径1：输出被截断（max_tokens）

**触发条件：** `response.stop_reason == "max_tokens"`，模型话说一半 token 用完了。

**恢复逻辑：**
1. 第一次触发：把 `max_tokens` 从 8K 升级到 64K，**不追加截断内容**，直接重试
2. 64K 还不够：保存截断输出，注入续写提示，让模型接着说，最多3次
3. 3次还不够：退出

**为什么第一次不追加截断内容？** 截断的内容是不完整的，追加进 messages 会污染上下文。直接用更大的 token 限制重试同一个请求，让模型有机会输出完整内容。

```python
if response.stop_reason == "max_tokens":
    # 第一次：升级token上限，不追加截断内容
    if not state.has_escalated:
        max_tokens = ESCALATED_MAX_TOKENS   # 8000 -> 64000
        state.has_escalated = True
        continue  # 回到循环开头，用新的max_tokens重试

    # 64K还不够：保存截断输出 + 注入续写提示
    messages.append({"role": "assistant", "content": response.content})
    if state.recovery_count < MAX_RECOVERY_RETRIES:  # 最多3次
        messages.append({"role": "user", "content": CONTINUATION_PROMPT})
        state.recovery_count += 1
        continue

    # 超过3次，退出
    return
```

---

### 路径2：上下文超限（prompt_too_long）

**触发条件：** API 抛出异常，错误信息里包含 `prompt_too_long` / `context_length_exceeded` 等关键词。

**恢复逻辑：**
1. 第一次触发：调用 `reactive_compact` 压缩 messages，重试
2. 压缩后还是超限：退出（再压缩也没用）

**为什么只能压缩一次？** 压缩后如果还是 prompt_too_long，说明问题不是消息条数，而是单条消息本身就太大，再压缩也没有效果。

```python
except Exception as e:
    if is_prompt_too_long_error(e):
        if not state.has_attempted_reactive_compact:
            messages[:] = reactive_compact(messages)  # 就地修改messages列表
            state.has_attempted_reactive_compact = True
            continue  # 回到循环开头重试

        # 压缩过了还是超限，退出
        messages.append({"role": "assistant", "content": [
            {"type": "text", "text": "[Error] Context too large, cannot continue."}]})
        return
```

**`messages[:] = ...` 和 `messages = ...` 的区别：**
- `messages = reactive_compact(messages)` 创建了一个新列表，外部的 `messages` 变量不会更新
- `messages[:] = reactive_compact(messages)` 就地修改原列表的内容，外部引用也会看到变化

---

### 路径3：临时故障（429/529）

**触发条件：** API 返回429限流或529过载。

**恢复逻辑：** 指数退避重试，连续3次529切换备用模型。

```python
def with_retry(fn, state: RecoveryState):
    for attempt in range(MAX_RETRIES):  # 最多重试10次
        try:
            result = fn()
            state.consecutive_529 = 0  # 成功了，重置529计数
            return result
        except Exception as e:
            name = type(e).__name__
            msg = str(e).lower()

            # 429限流
            if "ratelimit" in name.lower() or "429" in msg:
                delay = retry_delay(attempt)  # 计算等待时间
                time.sleep(delay)             # 等待
                continue                      # 重试

            # 529过载
            if "overloaded" in name.lower() or "529" in msg or "overloaded" in msg:
                state.consecutive_529 += 1
                if state.consecutive_529 >= MAX_CONSECUTIVE_529:  # 连续3次
                    if FALLBACK_MODEL:
                        state.current_model = FALLBACK_MODEL  # 切换备用模型
                        state.consecutive_529 = 0
                delay = retry_delay(attempt)
                time.sleep(delay)
                continue

            # 不是瞬态错误，直接抛出给外层处理
            raise

    raise RuntimeError(f"Max retries ({MAX_RETRIES}) exceeded")
```

---

## 四、指数退避详解

### 核心公式

```python
def retry_delay(attempt, retry_after=None):
    if retry_after:           # 如果服务器返回了 Retry-After header，优先用那个值
        return retry_after
    base = min(BASE_DELAY_MS * (2 ** attempt), 32000) / 1000  # 基础等待时间（秒）
    jitter = random.uniform(0, base * 0.25)                   # 随机抖动（0~25%）
    return base + jitter
```

### 逐行解释

- `BASE_DELAY_MS * (2 ** attempt)`：基础等待时间随重试次数指数增长
  - attempt=0：500 × 1 = 500ms
  - attempt=1：500 × 2 = 1000ms
  - attempt=2：500 × 4 = 2000ms
  - attempt=3：500 × 8 = 4000ms
- `min(..., 32000)`：设置上限32秒，不会无限增长
- `/ 1000`：毫秒转秒
- `random.uniform(0, base * 0.25)`：加随机抖动

### 为什么要加随机抖动？

**场景：** 100个客户端同时对同一个 API 发请求，同时收到429错误，如果退避时间完全一样，它们会在**同一时刻**同时重试，再次打爆服务器，形成"惊群效应"。

加随机抖动后，每个客户端的等待时间略有不同，重试时间错开，服务器压力被分散。

---

## 五、RecoveryState 详解

```python
class RecoveryState:
    def __init__(self):
        self.has_escalated = False                   # 是否已经把max_tokens从8K升到64K
        self.recovery_count = 0                      # 已经续写了几次（上限3次）
        self.consecutive_529 = 0                     # 连续529过载次数（达到3次切换模型）
        self.has_attempted_reactive_compact = False  # 是否已经做过reactive compact
        self.current_model = PRIMARY_MODEL           # 当前使用的模型（可能切换到备用）
```

**为什么要用一个类来追踪状态，而不是用普通变量？**

因为这些状态需要在 `agent_loop` 和 `with_retry` 两个函数之间共享。用类封装后，传一个 `state` 对象就能在任意地方读写，代码更清晰。

---

## 六、完整代码逐段解释

### 常量定义

```python
ESCALATED_MAX_TOKENS = 64000   # 路径1：升级后的token上限
DEFAULT_MAX_TOKENS = 8000      # 默认token上限
MAX_RECOVERY_RETRIES = 3       # 路径1：续写最多3次
MAX_RETRIES = 10               # 路径3：最多重试10次
BASE_DELAY_MS = 500            # 路径3：基础等待500ms
MAX_CONSECUTIVE_529 = 3        # 路径3：连续3次529切换模型
CONTINUATION_PROMPT = (
    "Output token limit hit. Resume directly — "
    "no apology, no recap. Pick up mid-thought."
)  # 路径1：续写提示，让模型接着刚才说
```

### is_prompt_too_long_error

```python
def is_prompt_too_long_error(e: Exception) -> bool:
    msg = str(e).lower()  # 把错误信息转成小写
    return (("prompt" in msg and "long" in msg)   # "prompt is too long"
            or "prompt_is_too_long" in msg         # 精确错误码
            or "context_length_exceeded" in msg    # OpenAI风格的错误码
            or "max_context_window" in msg)        # 另一种表达
```

为什么要检查这么多关键词？不同 API 提供商返回的错误信息格式不同，多检查几种保证兼容性。

### reactive_compact（教学简化版）

```python
def reactive_compact(messages: list) -> list:
    # 教学版：只保留最后5条消息
    tail = messages[-5:]
    return [{"role": "user",
             "content": "[Reactive compact] Earlier conversation trimmed. "
                        "Continue from where you left off."}, *tail]
    # 真实版：调用LLM生成压缩摘要，然后替换messages
```

### agent_loop 完整结构

```python
def agent_loop(messages: list, context: dict):
    system = get_system_prompt(context)
    state = RecoveryState()         # 每次新任务重置状态
    max_tokens = DEFAULT_MAX_TOKENS # 从默认8K开始

    while True:
        # ── LLM调用：with_retry处理429/529，外层except处理其他错误 ──
        try:
            response = with_retry(
                lambda mt=max_tokens, mdl=state.current_model:
                    client.messages.create(
                        model=mdl, system=system, messages=messages,
                        tools=TOOLS, max_tokens=mt),
                state)
        except Exception as e:
            # 路径2：prompt_too_long
            if is_prompt_too_long_error(e):
                if not state.has_attempted_reactive_compact:
                    messages[:] = reactive_compact(messages)
                    state.has_attempted_reactive_compact = True
                    continue
                return  # 压缩过了还是超限，退出

            # 其他不可恢复的错误
            return

        # ── 路径1：max_tokens检查（必须在追加messages之前！）──
        if response.stop_reason == "max_tokens":
            if not state.has_escalated:
                max_tokens = ESCALATED_MAX_TOKENS
                state.has_escalated = True
                continue  # 不追加，直接重试
            messages.append({"role": "assistant", "content": response.content})
            if state.recovery_count < MAX_RECOVERY_RETRIES:
                messages.append({"role": "user", "content": CONTINUATION_PROMPT})
                state.recovery_count += 1
                continue
            return

        # ── 正常完成：追加assistant消息 ──
        messages.append({"role": "assistant", "content": response.content})

        if response.stop_reason != "tool_use":
            return  # 任务完成，退出

        # ── 工具执行 ──
        results = []
        for block in response.content:
            if block.type != "tool_use":
                continue
            handler = TOOL_HANDLERS.get(block.name)
            output = handler(**block.input) if handler else f"Unknown: {block.name}"
            results.append({"type": "tool_result",
                            "tool_use_id": block.id, "content": output})
        messages.append({"role": "user", "content": results})

        # 每轮工具执行后更新context和system prompt
        context = update_context(context, messages)
        system = get_system_prompt(context)
```

**重要细节：`max_tokens` 检查必须在 `messages.append` 之前！**

如果先追加了截断内容再检查，context 就被污染了。正确顺序是：先检查 stop_reason，只有正常完成才追加。

---

## 七、相对 s10 的变更总结

| 组件 | s10 | s11 |
|------|-----|-----|
| 错误处理 | 无（直接崩溃） | 三条恢复路径 |
| LLM调用 | 裸调用 | `with_retry` 包裹 |
| 新增类 | — | `RecoveryState` |
| 新增函数 | — | `with_retry`, `retry_delay`, `reactive_compact`, `is_prompt_too_long_error` |
| 新增常量 | — | `ESCALATED_MAX_TOKENS`, `MAX_RETRIES`, `BASE_DELAY_MS`, `MAX_CONSECUTIVE_529` |

---

## 八、面试题

**Q1：什么是指数退避？为什么要加随机抖动？**

指数退避是一种重试策略：每次重试前等待时间按指数增长（0.5s → 1s → 2s → 4s...），并设置上限。加随机抖动是为了防止"惊群效应"——多个客户端同时失败时，如果退避时间完全相同，它们会在同一时刻同时重试，再次打爆服务器。抖动让每个客户端的等待时间略有差异，分散重试压力。

**Q2：路径1第一次 max_tokens 为什么不追加截断内容就直接重试？**

截断内容是不完整的，追加进 messages 会污染上下文，导致模型看到一个"半截话"然后继续，输出质量很差。直接用更大的 token 限制重试同一个请求，让模型有机会从头输出完整内容。

**Q3：reactive_compact 为什么只能用一次？**

压缩后如果还是 prompt_too_long，说明问题不是消息条数太多，而是单条消息本身就极大（比如读入了一个超大文件）。对这种情况再压缩消息条数没有任何帮助，只能退出。

**Q4：429 和 529 的区别是什么？处理方式有什么不同？**

- 429（Rate Limit）：你的请求频率超过了 API 限制，等一等就好
- 529（Overloaded）：服务器本身过载，不是你的问题

两者都用指数退避，但529额外有一个"连续3次切换备用模型"的机制——因为连续529说明主模型可能长时间不可用，切换到较小的备用模型能更快恢复服务。

**Q5：`messages[:] = new_list` 和 `messages = new_list` 有什么区别？**

- `messages = new_list`：让 `messages` 变量指向一个新列表，但外部传入的原列表不受影响
- `messages[:] = new_list`：就地修改原列表的内容，所有持有原列表引用的地方都会看到变化

在 `agent_loop` 里用 `messages[:] = reactive_compact(messages)` 是为了确保压缩后的内容对调用者可见。

---

## 九、下一步：Day 12 — s12 Task System

Agent 现在能在错误中自动恢复了。但它处理的任务仍然是"一次性"的——你给它一个任务，它做完，结束。

**s12 要解决的问题：** 能不能让 Agent 管理一个任务列表，有依赖关系、持久化到磁盘、跨会话能恢复？

TODO 列表（s05）不是任务系统：TODO 是内存里的数组，进程退出就消失。Task System 是有依赖、有状态、持久化的图（DAG）。