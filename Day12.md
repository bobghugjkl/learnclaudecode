# Day 12 — s12 Task System 完整学习笔记

> 学习日期：2026-05-22
> 项目：shareAI-lab/learn-claude-code
> 本节文件：`s12_task_system/code.py`

---

## 一、今天学了什么

**核心主题：把大目标拆成有依赖关系的小任务，持久化到磁盘。**

s05 的 TodoWrite 是内存列表，进程退出就没了，也没有依赖关系。s12 的 Task System 解决了这两个问题：每个任务是一个 JSON 文件，任务之间有 `blockedBy` 依赖，跨会话持久化在磁盘上。

---

## 二、今天遇到的问题和理解过程

### 问题1：不理解 `blockedBy` 是什么意思

**引导后的理解：**

`blockedBy` = "被谁阻塞" = "必须等谁完成才能开始"

```python
写API.blockedBy = ["task_schema"]
# 意思：写API 必须等 task_schema 完成之后才能开始
```

类比：盖房子必须先打地基才能盖墙。"盖墙"的 `blockedBy = ["打地基"]`。

### 问题2：看不懂列表推导式

原代码：
```python
unblocked = [t.subject for t in list_tasks()
             if t.status == "pending" and t.blockedBy
             and can_start(t.id)]
```

**展开成普通 for 循环：**
```python
unblocked = []
for t in list_tasks():
    if t.status == "pending":
        if t.blockedBy:
            if can_start(t.id):
                unblocked.append(t.subject)
```

---

## 三、核心数据结构

```python
@dataclass
class Task:
    id: str           # "task_1779442527_1464"  时间戳+随机数，保证唯一
    subject: str      # "setup database schema"  简短标题
    description: str  # 详细描述
    status: str       # "pending" | "in_progress" | "completed"
    owner: str | None # 认领者名字（多Agent场景防重复认领）
    blockedBy: list[str]  # 依赖的任务ID列表
```

**持久化格式**（`.tasks/{id}.json`）：
```json
{
  "id": "task_1779442527_1464",
  "subject": "setup database schema",
  "description": "Set up the initial database schema",
  "status": "completed",
  "owner": "agent",
  "blockedBy": []
}
```

---

## 四、状态机

```
pending ──claim──→ in_progress ──complete──→ completed
```

只有两个动作，三个状态，没有回退路径（教学版）。

---

## 五、五个核心函数详解

### can_start：依赖检查

```python
def can_start(task_id: str) -> bool:
    task = load_task(task_id)
    for dep_id in task.blockedBy:
        # 依赖任务的文件不存在 → 阻塞
        if not _task_path(dep_id).exists():
            return False
        # 依赖任务没完成 → 阻塞
        if load_task(dep_id).status != "completed":
            return False
    return True  # 所有依赖都完成了 → 可以开始
```

逻辑：遍历所有依赖，只要有**任何一个**不存在或没完成，就返回 False。

**为什么文件不存在也返回 False（而不是报错）？**
防止引用了错误的 task_id 时程序崩溃，安全降级为"阻塞"。

### claim_task：认领任务

```python
def claim_task(task_id: str, owner: str = "agent") -> str:
    task = load_task(task_id)
    # 检查1：任务必须是 pending 状态
    if task.status != "pending":
        return f"Task {task_id} is {task.status}, cannot claim"
    # 检查2：依赖必须全部完成
    if not can_start(task_id):
        deps = [d for d in task.blockedBy
                if not _task_path(d).exists() or load_task(d).status != "completed"]
        return f"Blocked by: {deps}"
    # 通过检查：认领
    task.owner = owner        # 记录认领者
    task.status = "in_progress"  # 状态变更
    save_task(task)           # 持久化到磁盘
    return f"Claimed {task_id} ({task.subject})"
```

### complete_task：完成并解锁下游

```python
def complete_task(task_id: str) -> str:
    task = load_task(task_id)
    if task.status != "in_progress":
        return f"Task {task_id} is {task.status}, cannot complete"
    task.status = "completed"
    save_task(task)
    # 扫描所有任务，找出刚刚被解锁的
    unblocked = [t.subject for t in list_tasks()
                 if t.status == "pending" and t.blockedBy and can_start(t.id)]
    msg = f"Completed {task_id} ({task.subject})"
    if unblocked:
        msg += f"\nUnblocked: {', '.join(unblocked)}"
    return msg
```

**为什么要扫描所有任务？**
完成一个任务可能解锁多个下游任务，需要告诉 Agent 哪些任务现在可以开始了。

### create_task：创建任务

```python
def create_task(subject: str, description: str = "",
                blockedBy: list[str] | None = None) -> Task:
    task = Task(
        id=f"task_{int(time.time())}_{random.randint(0, 9999):04d}",
        subject=subject,
        description=description,
        status="pending",
        owner=None,
        blockedBy=blockedBy or [],
    )
    save_task(task)  # 创建时立刻写磁盘
    return task
```

ID 用时间戳+随机数，简单且够用。

### save_task / load_task：持久化

```python
def save_task(task: Task):
    # asdict() 把 dataclass 转成字典，然后序列化成 JSON
    _task_path(task.id).write_text(json.dumps(asdict(task), indent=2))

def load_task(task_id: str) -> Task:
    # 读 JSON 文件，反序列化成 Task 对象
    return Task(**json.loads(_task_path(task_id).read_text()))
```

---

## 六、DAG 依赖链演示

```
setup database schema
        ↓
create API endpoints
        ↓
   write tests
```

运行结果：
```
# 创建三个任务
[create] setup database schema
[create] create API endpoints (blockedBy: setup database schema)
[create] write tests (blockedBy: create API endpoints)

# 认领并完成第一个
[claim] setup database schema → in_progress
[complete] setup database schema ✓
[unblocked] create API endpoints  ← 自动解锁

# 此时任务状态
✓ setup database schema    [completed]
○ create API endpoints     [pending]  ← 可领取
○ write tests              [pending]  ← 仍被阻塞
```

---

## 七、TodoWrite vs Task System 对比

| | TodoWrite (s05) | Task System (s12) |
|---|---|---|
| 存储 | 内存列表 | `.tasks/` JSON 文件 |
| 依赖 | 无 | `blockedBy` 依赖图 |
| 持久性 | 进程退出即丢 | 跨会话 |
| 多 Agent | 无 | `owner` 字段防重复认领 |
| 状态 | checked/unchecked | pending→in_progress→completed |

---

## 八、相对 s11 的变更

s12 简化了 s11 的错误恢复（去掉了 RecoveryState、退避等），专注于任务系统本身。两者是**独立层**，生产环境中可以自然组合。

新增内容：
- `Task` dataclass
- `.tasks/` 目录持久化
- 5个新工具：`create_task`, `list_tasks`, `get_task`, `claim_task`, `complete_task`
- `can_start` 依赖检查
- `complete_task` 完成后自动扫描解锁的下游任务

---

## 九、面试题

**Q1：Task System 和 TodoWrite 最本质的区别是什么？**

TodoWrite 是内存列表，进程退出就消失，没有依赖关系。Task System 把每个任务持久化为磁盘上的 JSON 文件，有 `blockedBy` 依赖关系，跨会话可恢复，多 Agent 场景下用 `owner` 字段防止重复认领。

**Q2：`can_start` 为什么要检查文件是否存在，而不是直接 load？**

如果依赖的任务 ID 写错了或者文件被删除，直接 `load_task` 会抛 `FileNotFoundError` 导致程序崩溃。先检查文件存在，不存在就返回 False（视为阻塞），是更安全的降级处理。

**Q3：`complete_task` 完成后为什么要扫描所有任务？**

完成一个任务可能同时解锁多个下游任务（比如 A 完成后，B 和 C 都在等 A）。扫描所有 pending 且有依赖的任务，用 `can_start` 检查哪些刚刚解锁，告知 Agent 下一步可以做什么。

**Q4：任务 ID 为什么用时间戳+随机数，而不是递增整数？**

递增整数需要一个全局计数器或锁来保证唯一性，多 Agent 并发创建时容易冲突。时间戳+随机数不需要协调，天然唯一（概率上）。CC 真实实现用递增整数+高水位标文件防 ID 重用，更严谨但更复杂。

---

## 十、下一步：Day 13 — s13 Background Tasks

任务图有了，但有些任务要跑很久（全量测试、部署）。Agent 不能干等一个慢操作。

s13 Background Tasks → 慢操作放后台，Agent 继续处理其他任务，后台跑完了通知它。