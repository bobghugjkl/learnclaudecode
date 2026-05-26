# Day 13 — s13 Background Tasks 完整学习笔记

> 学习日期：2026-05-22
> 项目：shareAI-lab/learn-claude-code
> 本节文件：`s13_background_tasks/code.py`

---

## 一、今天学了什么

**核心主题：慢操作丢到后台线程，Agent 继续处理其他任务。**

s12 的 Agent Loop 里所有工具都是同步执行的——`npm install` 要跑10分钟，整个循环就卡10分钟什么都做不了。s13 解决这个问题：慢操作扔到后台线程，Agent 继续转循环，后台跑完了把结果注入到对话里。

---

## 二、今天遇到的问题和理解过程

### 问题1：不理解线程有什么用

**当时的困惑：** `start_background_task` 里建了线程，不知道有什么意义。

**引导后的理解：**

不用线程的话：
```
Agent → bash "npm install" → 等10分钟 → 返回结果 → 继续下一步
                                ↑
                          整个程序卡在这里
```

用了线程之后：
```
Agent → bash "npm install" → 新建线程去跑 → 立刻返回 bg_0001 → 继续下一步
                                    ↓
                              线程在后台默默跑
                              跑完把结果存到background_results
```

类比洗衣机：
- 不用线程 = 站在洗衣机旁边等30分钟
- 用线程 = 按下启动键（`thread.start()`），然后去干别的，洗完自己存结果

### 问题2：不理解 `ready_ids` 是什么

```python
ready_ids = [bid for bid, task in background_tasks.items()
             if task["status"] == "completed"]
```

展开成普通 for 循环：
```python
ready_ids = []
for bid, task in background_tasks.items():
    if task["status"] == "completed":
        ready_ids.append(bid)
```

`background_tasks` 里可能同时有多个后台任务，有的还在跑（`running`），有的完成了（`completed`）。`ready_ids` 就是把已完成的挑出来，只处理这些。

---

## 三、三个全局变量

```python
background_tasks: dict[str, dict] = {}   # bg_id → {command, status, tool_use_id}
background_results: dict[str, str] = {}  # bg_id → 命令输出
background_lock = threading.Lock()       # 保证同一时刻只有一个线程操作上面两个字典
```

**为什么需要 Lock？**

主线程（Agent）和子线程（后台任务）同时读写同一个字典，会互相覆盖数据。`Lock` 保证同一时刻只有一个线程能操作字典，另一个等待。就像两个人同时编辑同一个 Excel 文件会出问题，Lock 让他们排队操作。

---

## 四、核心函数详解

### should_run_background：判断是否走后台

```python
def should_run_background(tool_name: str, tool_input: dict) -> bool:
    # 优先：模型显式请求后台执行
    if tool_input.get("run_in_background"):
        return True
    # 兜底：关键词启发式判断
    return is_slow_operation(tool_name, tool_input)

def is_slow_operation(tool_name: str, tool_input: dict) -> bool:
    if tool_name != "bash":
        return False
    cmd = tool_input.get("command", "").lower()
    slow_keywords = ["install", "build", "test", "deploy", "compile",
                     "docker build", "pip install", "npm install", ...]
    return any(kw in cmd for kw in slow_keywords)
```

两条路径：
1. 模型在调用 bash 时传了 `run_in_background=True` → 直接走后台（模型自己判断）
2. 模型没传 → 用关键词猜（`install`、`build` 等慢操作关键词）

### start_background_task：启动后台线程

```python
def start_background_task(block) -> str:
    global _bg_counter
    _bg_counter += 1
    bg_id = f"bg_{_bg_counter:04d}"  # 递增ID，有序，如 bg_0001

    def worker():
        result = execute_tool(block)      # 实际执行命令
        with background_lock:
            background_tasks[bg_id]["status"] = "completed"  # 更新状态
            background_results[bg_id] = result               # 存结果

    with background_lock:
        background_tasks[bg_id] = {       # 注册任务
            "tool_use_id": block.id,
            "command": block.input.get("command", ""),
            "status": "running",
        }
    thread = threading.Thread(target=worker, daemon=True)
    thread.start()   # 按下启动键，函数立刻返回
    return bg_id     # 不等命令跑完，立刻返回bg_id
```

**`daemon=True` 的作用：** 主线程退出时，daemon 线程自动跟着退出。如果是 `daemon=False`，主程序想退出但后台线程还在跑，程序会卡着等线程跑完。

**递增ID vs 时间戳+随机数（s12对比）：**
- s12 用 `task_{timestamp}_{random}`：无序，但不需要全局计数器
- s13 用 `bg_{counter:04d}`：有序，能看出任务创建先后顺序

### collect_background_results：收集通知

```python
def collect_background_results() -> list[str]:
    # 找出所有已完成的任务ID
    with background_lock:
        ready_ids = [bid for bid, task in background_tasks.items()
                     if task["status"] == "completed"]
    notifications = []
    for bg_id in ready_ids:
        with background_lock:
            task = background_tasks.pop(bg_id)       # 取出并删除，防止重复通知
            output = background_results.pop(bg_id, "")
        notifications.append(
            f"<task_notification>\n"
            f"  <task_id>{bg_id}</task_id>\n"
            f"  <status>completed</status>\n"
            f"  <command>{task['command']}</command>\n"
            f"  <summary>{output[:200]}</summary>\n"
            f"</task_notification>")
    return notifications
```

`.pop(bg_id)` = 从字典里取出这个任务，同时把它删掉。取完就删，防止下一轮重复通知。

**为什么用 XML 格式通知？**
和 s07 Skill Loading 一样的思路——XML 标签让 LLM 能清晰识别这是结构化通知，而不是普通文本。

---

## 五、Agent Loop 的变化（对比 s01）

**s01 的工具执行（全部同步）：**
```python
for block in response.content:
    if block.type == "tool_use":
        output = TOOL_HANDLERS[block.name](**block.input)  # 同步等待
        results.append({"type": "tool_result", ...})
```

**s13 的工具执行（慢操作异步）：**
```python
for block in response.content:
    if block.type != "tool_use":
        continue
    if should_run_background(block.name, block.input):
        bg_id = start_background_task(block)          # 扔后台，立刻返回
        results.append({"type": "tool_result",
            "tool_use_id": block.id,
            "content": f"[Background task {bg_id} started]..."})  # 占位结果
    else:
        output = execute_tool(block)                  # 快操作同步执行
        results.append({"type": "tool_result", ...})

# 通知和工具结果合并成一条 user 消息
user_content = []
bg_notifications = collect_background_results()
if bg_notifications:
    for notif in bg_notifications:
        user_content.append({"type": "text", "text": notif})
user_content.extend(results)
messages.append({"role": "user", "content": user_content})
```

关键点：慢操作先回一个占位 `tool_result`，LLM 知道"这个命令还在跑"，可以先做别的。后台完成后，通知作为独立 text block 和当前轮的 tool_result 一起组成 user 消息。

---

## 六、完整执行流程

```
Turn 1:
  LLM → bash "pip list" (run_in_background=true)
  → start_background_task → bg_0001（线程启动，立刻返回）
  → tool_result: "[Background task bg_0001 started]"
  → LLM: "OK，我去找Python文件"

Turn 2:
  LLM → bash "find . -name *.py"（快操作，同步执行）
  → collect_background_results: bg_0001完成了！
  → user消息 = <task_notification>bg_0001结果</task_notification> + tool_result
  → LLM 同时看到：找文件的结果 + pip list 的通知
```

---

## 七、实际运行结果

```
s13 >> Run pip list in the background and find all Python files
> bash
  [background] dispatched bg_0001: pip list    ← pip list 送到后台
> bash
  （Agent 继续找Python文件，没有等pip list）
  [background done] bg_0001: pip list (523 chars)  ← 后台跑完
  [inject] 1 background notification(s)             ← 注入通知
```

验证了核心机制：后台任务不阻塞主循环。

---

## 八、相对 s12 的变更

| 组件 | s12 | s13 |
|------|-----|-----|
| 执行模型 | 全部同步 | 慢操作后台线程+通知注入 |
| 新增 | — | `threading`, `background_tasks`, `background_results`, `background_lock` |
| 新函数 | — | `should_run_background`, `is_slow_operation`, `start_background_task`, `collect_background_results` |
| 通知格式 | — | `<task_notification>` XML |
| bash工具 | `command` | `command` + `run_in_background` 参数 |

---

## 九、知识串联

| 概念 | 来自 | s13 的体现 |
|------|------|-----------|
| Agent Loop while True | s01 | 主循环继续转，不被慢操作阻塞 |
| Tool dispatch map | s02 | `execute_tool` 统一分发 |
| XML格式注入 | s07 Skill Loading | `<task_notification>` 通知格式 |
| 持久化任务 | s12 Task System | 可与后台任务结合（慢任务放后台） |

---

## 十、面试题

**Q1：什么是 daemon 线程？为什么后台任务要用 `daemon=True`？**

daemon 线程是"守护线程"，主线程退出时自动跟着退出。后台任务用 `daemon=True` 是因为：如果主程序（Agent）退出了，后台还在跑 `npm install` 没有意义，结果也没人收。用 `daemon=False` 的话主程序想退出会卡着等所有线程跑完。

**Q2：为什么后台任务完成后不复用原来的 `tool_use_id`，而是用 `<task_notification>`？**

Messages API 要求每个 `tool_use` 必须对应一个 `tool_result`，配对是一对一的。慢操作已经用占位内容回了 `tool_result`，配对已经完成。后台完成是一个独立事件，用 `<task_notification>` 作为普通 text block 注入，不破坏工具配对语义。

**Q3：`background_lock` 为什么每次操作字典都要加锁，而不是只加一次？**

`with background_lock:` 是上下文管理器，代码块执行完自动释放锁。如果一直持有锁，后台线程永远无法写入结果，会死锁。每次操作加锁、操作完释放，让主线程和子线程交替使用字典。

**Q4：`ready_ids` 为什么要先收集，再循环处理，而不是直接在 `background_tasks.items()` 里 pop？**

在迭代字典（`for bid, task in background_tasks.items()`）的同时修改字典（`pop`）会抛 `RuntimeError: dictionary changed size during iteration`。先收集 `ready_ids`，再单独循环处理，避免这个问题。

---

## 十一、下一步：Day 14 — s14 Cron Scheduler

后台任务解决了"慢操作不阻塞"。但如果想定时做某件事——"每天早上9点跑测试"、"每5分钟检查服务器状态"呢？

s14 Cron Scheduler → 给 Agent 装一个闹钟，定时触发任务。        