# Day 14 — s14 Cron Scheduler 完整学习笔记

> 学习日期：2026-05-25
> 项目：shareAI-lab/learn-claude-code
> 本节文件：`s14_cron_scheduler/code.py`

---

## 一、今天学了什么

**核心主题：给 Agent 装一个闹钟，定时自动触发任务，不需要人手动输入。**

s13 解决了"慢操作不阻塞"，但所有操作仍然是人手动触发的。s14 解决"周期性任务"：注册一次，到点自动跑。

---

## 二、今天遇到的问题和理解过程

### 问题1：不知道 cron 表达式是什么

**引导后的理解：**

```
分钟  小时  日  月  星期
 0    9    *   *    *     → 每天9点0分
*/5   *    *   *    *     → 每5分钟
 0    9    *   *   1-5    → 周一到周五早上9点
```

五段从左到右：分钟、小时、日、月、星期。`*` 表示"每个"，`*/N` 表示"每N个"，`N-M` 表示范围。

### 问题2：不理解为什么需要 `_last_fired`

**引导后的理解：**

调度器每秒检查一次，一分钟会检查60次。去掉 `_last_fired` 的话，同一分钟会触发60次。

`_last_fired[job.id] = minute_marker` 记录"这个任务在这一分钟已经触发过了"，保证同一分钟只触发一次。

### 问题3：`blocking=False` 是什么意思

**引导后的理解：**

- `blocking=False` → 抢不到锁就跳过，继续下一轮循环
- `blocking=True` → 抢不到锁就一直等

Queue Processor 用 `blocking=False` 是因为：Agent 正在处理用户输入时，不能强行插入定时任务，跳过就好，0.2秒后再试。

---

## 三、核心数据结构

```python
@dataclass
class CronJob:
    id: str          # "cron_508109"
    cron: str        # "*/2 * * * *"  cron 表达式
    prompt: str      # "Run the date command"  触发时注入的消息
    recurring: bool  # True=周期性，False=一次性触发完删除
    durable: bool    # True=写磁盘跨会话保留，False=仅内存
```

---

## 四、四层架构

```
1. Scheduler（调度线程）   每秒检查时间 → 时间到了塞进队列
        ↓
2. cron_queue（队列）      已触发但还没执行的任务
        ↓
3. Queue Processor        每0.2秒检查队列 + Agent空闲 → 启动执行
        ↓
4. agent_loop（消费者）    从队列取任务注入消息 → LLM执行
```

三个线程并行跑，通过 `cron_queue` 和 `agent_lock` 通信：
- **主线程**：等用户输入
- **调度线程**：每秒检查时间
- **队列处理器**：每0.2秒检查队列

---

## 五、完整函数调用流程

### 启动时

```python
load_durable_jobs()                           # 从 .scheduled_tasks.json 恢复持久化任务
Thread(cron_scheduler_loop, daemon=True)      # 调度线程开始轮询
Thread(queue_processor_loop, daemon=True)     # 队列处理器开始等待
```

### 用户注册定时任务

```
用户输入 → agent_loop → LLM → 调用 schedule_cron 工具
  → schedule_job(cron, prompt, recurring, durable)
    → validate_cron(cron)           # 检查表达式合不合法
    → CronJob 写入 scheduled_jobs   # 内存注册
    → durable=True → save_durable_jobs()  # 写磁盘
```

### 时间到了（调度线程）

```python
def cron_scheduler_loop():
    while True:
        time.sleep(1)                          # 每秒检查一次
        now = datetime.now()
        minute_marker = now.strftime("%Y-%m-%d %H:%M")  # 防重复触发的标记
        with cron_lock:
            for job in list(scheduled_jobs.values()):
                if cron_matches(job.cron, now):            # 时间匹配？
                    if _last_fired.get(job.id) != minute_marker:  # 这分钟没触发过？
                        cron_queue.append(job)             # 塞进队列
                        _last_fired[job.id] = minute_marker
                    if not job.recurring:
                        scheduled_jobs.pop(job.id)         # 一次性任务触发后删除
```

### 队列处理器发现任务

```python
def queue_processor_loop():
    while True:
        time.sleep(0.2)
        if not has_cron_queue():        # 队列空？跳过
            continue
        if not agent_lock.acquire(blocking=False):  # Agent忙？跳过
            continue
        try:
            if has_cron_queue():
                run_agent_turn_locked() # 启动一轮agent_loop
        finally:
            agent_lock.release()
```

### agent_loop 消费队列

```python
fired = consume_cron_queue()           # 取出所有待触发任务
for job in fired:
    messages.append({"role": "user",
                     "content": f"[Scheduled] {job.prompt}"})  # 注入消息
# 然后正常跑 agent_loop，LLM 看到消息执行任务
```

---

## 六、cron_matches：五段式匹配

```python
def cron_matches(cron_expr: str, dt: datetime) -> bool:
    fields = cron_expr.strip().split()
    minute, hour, dom, month, dow = fields
    dow_val = (dt.weekday() + 1) % 7  # Python Monday=0 → cron Sunday=0

    m = _cron_field_matches(minute, dt.minute)
    h = _cron_field_matches(hour, dt.hour)
    dom_ok = _cron_field_matches(dom, dt.day)
    month_ok = _cron_field_matches(month, dt.month)
    dow_ok = _cron_field_matches(dow, dow_val)

    if not (m and h and month_ok):
        return False
    # 日和星期同时约束时，任一匹配即可（OR语义）
    if dom == "*" and dow == "*": return True
    if dom == "*": return dow_ok
    if dow == "*": return dom_ok
    return dom_ok or dow_ok
```

**为什么日和星期用 OR？**
`"0 9 1 * 1"` 表示"每月1号 OR 每周一的早上9点"，这是标准 Unix cron 语义。

---

## 七、Durable vs Session-only

| | Durable | Session-only |
|---|---|---|
| 存储 | `.scheduled_tasks.json` | 内存 |
| 重启后 | 恢复 | 丢失 |
| 适用场景 | 长期周期任务 | 临时提醒 |

**重要前提：** Durable 只意味着任务定义跨重启保留。进程关闭，调度也停。下次启动时调度器才会重新开始检查时间。如果需要"即使应用关闭也能定时跑"，要用系统 crontab。

---

## 八、实际运行结果

```
[queue processor] started
s14 >> Schedule a task to run "date" command every 2 minutes
> schedule_cron
  [cron register] cron_508109 '*/2 * * * *' → Run the "date" command
Scheduled cron_508109: '*/2 * * * *' → Run the "date" command
  [cron fire] cron_508109 → Run the "date" command   ← 没有人输入，自动触发
> bash                                                 ← Agent 自动执行
  [cron fire] cron_508109 → Run the "date" command   ← 下一次触发
```

验证了：注册完不用管，到点自动跑。

---

## 九、知识串联

| 概念 | 来自 | s14 的体现 |
|------|------|-----------|
| daemon 线程 | s13 | 调度线程和队列处理器都是 daemon=True |
| threading.Lock | s13 | cron_lock 保护 scheduled_jobs，agent_lock 防止并发执行 |
| 持久化 JSON | s12 Task System | .scheduled_tasks.json 存 durable 任务 |
| agent_loop | s01 | 定时触发后走同样的 while True 循环 |
| 消息注入 | s07 Skill Loading | `[Scheduled] prompt` 注入到 messages |

---

## 十、相对 s13 的变更

| 组件 | s13 | s14 |
|------|-----|-----|
| 触发方式 | 用户手动 | 调度线程自动 |
| 新类型 | — | CronJob dataclass |
| 新线程 | 后台执行线程 | + 调度线程 + 队列处理器线程 |
| 新存储 | — | .scheduled_tasks.json |
| 新工具 | 8个 | + schedule_cron, list_crons, cancel_cron（11个） |

---

## 十一、面试题

**Q1：调度器为什么每秒检查一次，而不是每分钟？**

cron 表达式最小粒度是分钟，每分钟检查一次理论上够用。但每秒检查能更精确地在分钟开始时触发（而不是最多延迟59秒），代价只是多一些 CPU 空转，可以接受。

**Q2：`_last_fired` 为什么用 `"YYYY-MM-DD HH:MM"` 格式，而不是只用 `"HH:MM"`？**

只用 `"HH:MM"` 的话，比如今天9:00触发了，明天9:00的 `minute_marker` 也是 `"09:00"`，和 `_last_fired` 里存的一样，会被误判为"已触发过"，导致明天不触发。加上日期前缀 `"YYYY-MM-DD"` 就不会有这个问题。

**Q3：Queue Processor 为什么用 `agent_lock.acquire(blocking=False)` 而不是 `blocking=True`？**

`blocking=True` 会一直等到 Agent 空闲，期间阻塞队列处理器线程。用 `blocking=False` 抢不到就跳过，0.2秒后再试，不会卡住。用户正在和 Agent 交互时，定时任务会等用户交互结束再执行，不会强行打断。

**Q4：一次性任务（`recurring=False`）触发后在哪里被删除？**

在 `cron_scheduler_loop` 里，触发后立刻 `scheduled_jobs.pop(job.id)`，如果是 durable 的还会调用 `save_durable_jobs()` 更新磁盘文件。

---

## 十二、下一步：Day 15 — 阶段回顾（s09-s14）

s09-s14 这六天覆盖了：Memory（跨会话记忆）、System Prompt（运行时组装）、Error Recovery（错误恢复）、Task System（持久化任务图）、Background Tasks（异步执行）、Cron Scheduler（定时触发）。

下一步是阶段性回顾，然后进入多 Agent 协作部分（s15 Agent Teams）。