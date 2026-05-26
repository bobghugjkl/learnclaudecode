# Day 19 — s18 Worktree Isolation 完整学习笔记

> 学习日期：2026-05-26
> 项目：shareAI-lab/learn-claude-code
> 本节文件：`s18_worktree_isolation/code.py`

---

## 一、今天学了什么

**核心主题：给每个任务分配独立的工作目录，队友之间互不干扰。**

s17 里 alice 和 bob 都在同一个目录下工作，同时改 `config.py` 会互相覆盖。s18 用 git worktree 解决这个问题——每个任务有自己的独立文件夹和独立分支。

---

## 二、什么是 git worktree

同一个 git 仓库，创建多个独立的工作目录，每个目录对应一个分支，可以同时工作，互不干扰。

```
仓库/
  .git/                      ← 共享的git数据库
  .worktrees/
    db-setup/                ← alice 在这里工作，分支 wt/db-setup
    ui-login/                ← bob 在这里工作，分支 wt/ui-login
```

alice 在 `db-setup/` 下改文件，bob 在 `ui-login/` 下改文件，即使改同名文件也不会冲突——不同目录，不同分支。

---

## 三、五个核心 API 大白话解释

### ① create_worktree(name, task_id)
- **干什么：** 在 `.worktrees/` 下新建文件夹，同时创建 git 分支
- **类比：** 给队友分配一个独立的办公桌
- **底层命令：** `git worktree add .worktrees/db-setup -b wt/db-setup HEAD`

```python
def create_worktree(name: str, task_id: str = "") -> str:
    validate_worktree_name(name)          # 先校验名字安全
    path = WORKTREES_DIR / name
    ok, result = run_git(["worktree", "add", str(path), "-b", f"wt/{name}", "HEAD"])
    if not ok:
        return f"Git error: {result}"
    if task_id:
        bind_task_to_worktree(task_id, name)  # 同时绑定任务
    log_event("create", name, task_id)
    return f"Worktree '{name}' created at {path}"
```

### ② bind_task_to_worktree(task_id, worktree_name)
- **干什么：** 在任务 JSON 里写上 `"worktree": "db-setup"`
- **类比：** 在任务单上写"这个任务在3号办公桌完成"
- **注意：** 不改任务状态，还是 `pending`，等队友来认领

```python
def bind_task_to_worktree(task_id: str, worktree_name: str):
    task = load_task(task_id)
    task.worktree = worktree_name  # 只写这一个字段
    save_task(task)                # 状态保持 pending
```

### ③ validate_worktree_name(name)
- **干什么：** 检查名字只包含字母数字和 `._-`，防止路径穿越攻击
- **类比：** 检查办公桌编号不能含 `/` 或 `..`

```python
VALID_WT_NAME = re.compile(r'^[A-Za-z0-9._-]{1,64}$')

def validate_worktree_name(name: str) -> str | None:
    if not name:
        return "Worktree name cannot be empty"
    if name == "." or name == "..":
        return f"'{name}' is not a valid worktree name"
    if not VALID_WT_NAME.match(name):
        return "只允许字母、数字、点、下划线、横线（1-64字符）"
    return None
```

**为什么要校验？** worktree 名字会拼进文件路径。如果传入 `"../../../etc"`：
```
.worktrees/../../../etc  →  跑到系统目录去了
```
这叫路径穿越攻击，和 s02 的 `safe_path` 是同样的安全思路。

### ④ remove_worktree(name, discard_changes=False)
- **干什么：** 删掉文件夹和对应分支
- **类比：** 任务做完了，收回这个办公桌
- **注意：** 有未提交改动时拒绝删除，要强制删除必须传 `discard_changes=True`

```python
def remove_worktree(name: str, discard_changes: bool = False) -> str:
    err = validate_worktree_name(name)
    if err:
        return err
    if not discard_changes:
        files, commits = _count_worktree_changes(path)
        if files > 0 or commits > 0:
            return "有未提交改动，用 discard_changes=true 强制删除"
    run_git(["worktree", "remove", str(path), "--force"])  # 删目录
    run_git(["branch", "-D", f"wt/{name}"])                # 删分支
    log_event("remove", name)
```

### ⑤ keep_worktree(name)
- **干什么：** 不删，留着分支等人工 review 后合并
- **类比：** 改动需要老板检查，先保留着

```python
def keep_worktree(name: str) -> str:
    log_event("keep", name)
    return f"Worktree '{name}' kept for review (branch: wt/{name})"
```

---

## 四、cwd 切换机制

每个队友线程有自己的 `wt_ctx` 字典，记录当前工作目录：

```python
wt_ctx = {"path": None}  # 初始在主目录

def _wt_cwd() -> Path | None:
    p = wt_ctx["path"]
    return Path(p) if p else None

# 工具全部包一层，传入 cwd
def _run_bash(command: str) -> str:
    return run_bash(command, cwd=_wt_cwd())
def _run_read(path: str) -> str:
    return run_read(path, cwd=_wt_cwd())
def _run_write(path: str, content: str) -> str:
    return run_write(path, content, cwd=_wt_cwd())
```

认领任务时自动切换：
```python
def _run_claim_task(task_id: str):
    result = claim_task(task_id, owner=name)
    if "Claimed" in result:
        task = load_task(task_id)
        if task.worktree:
            wt_ctx["path"] = str(WORKTREES_DIR / task.worktree)  # 切换到worktree
        else:
            wt_ctx["path"] = None
    return result

def _run_complete_task(task_id: str):
    result = complete_task(task_id)
    wt_ctx["path"] = None  # 完成后回主目录
    return result
```

**设计思路：** 不改全局的 `run_bash`，而是每个队友线程有自己的包装函数。每个队友的 `wt_ctx` 是独立的，互不影响。

---

## 五、完整使用流程

```
Lead:
  1. create_task("建数据库") → task_001
  2. create_worktree("db-setup", task_id="task_001")
     → git worktree add .worktrees/db-setup -b wt/db-setup HEAD
     → bind_task_to_worktree("task_001", "db-setup")
     → task_001.worktree = "db-setup"，status 仍是 pending
  3. spawn_teammate("alice", ...)

Alice:
  4. idle_poll → scan_unclaimed_tasks → 发现 task_001
  5. _run_claim_task("task_001")
     → claim 成功
     → 读到 task.worktree = "db-setup"
     → wt_ctx["path"] = ".worktrees/db-setup"
  6. 之后所有 bash/read/write 都在 .worktrees/db-setup/ 下执行
  7. _run_complete_task("task_001")
     → wt_ctx["path"] = None（回主目录）

Lead 收尾:
  8a. remove_worktree("db-setup") → 删掉（有改动时拒绝）
  8b. keep_worktree("db-setup")   → 留着等 review
```

---

## 六、事件日志

每次生命周期操作写入 `.worktrees/events.jsonl`：

```python
def log_event(event_type: str, worktree_name: str, task_id: str = ""):
    event = {"type": event_type, "worktree": worktree_name,
             "task_id": task_id, "ts": time.time()}
    # append to .worktrees/events.jsonl
```

事件类型：`create`、`remove`、`keep`。方便排查谁在什么时候创建/删除了哪个 worktree。

---

## 七、实际运行结果

```
> create_task
  [create] setup database
Created task_1779763887_4805: setup database

> create_worktree
  [bind] setup database → worktree:db-setup
  [worktree] created: db-setup
Worktree 'db-setup' created at .worktrees\db-setup

> get_task
{
  "id": "task_1779763887_4805",
  "subject": "setup database",
  "status": "pending",        ← 绑定不改状态
  "owner": null,
  "worktree": "db-setup"      ← 新增字段
}
```

**观察到的现象：**
1. `worktree: "db-setup"` 字段成功写入任务 JSON
2. `status: "pending"` 绑定后状态不变，等队友认领
3. Agent 发现 `wt/db-setup` 分支已存在，自动删旧分支再重建——Agent 的自我修复能力

---

## 八、知识串联

| 机制 | 来自 | s18 的体现 |
|------|------|-----------|
| safe_path 路径安全 | s02 Tool Use | validate_worktree_name 防路径穿越 |
| Task JSON 持久化 | s12 Task System | task.worktree 字段写入磁盘 |
| can_start 依赖检查 | s12 Task System | scan_unclaimed_tasks 过滤可认领任务 |
| daemon 线程 | s13 | 每个队友跑在独立线程，wt_ctx 各自独立 |
| cwd 参数 | Python subprocess | run_bash(cwd=...) 切换工作目录 |
| events.jsonl | s15 MessageBus | 同样的 append JSONL 审计日志格式 |

---

## 九、相对 s17 的变更

| 组件 | s17 | s18 |
|------|-----|-----|
| 工作目录 | 所有 Agent 共享 WORKDIR | 每个任务可绑定独立 git worktree |
| Task 数据结构 | id/subject/status/owner/blockedBy | + worktree 字段 |
| 队友工具 cwd | 始终 WORKDIR | 认领带 worktree 的任务时自动切换 |
| 新函数 | — | create_worktree, bind_task_to_worktree, remove_worktree, keep_worktree, validate_worktree_name |
| 安全 | 无 | name 校验 + 有改动时拒绝删除 |
| 审计 | 无 | events.jsonl 生命周期日志 |

---

## 十、面试题

**Q1：为什么用 git worktree 而不是直接创建普通文件夹？**

普通文件夹没有 git 版本控制，无法追踪改动、无法回滚、无法合并。git worktree 的每个目录有独立分支，改动被 git 追踪，完成后可以 review 再合并到主分支，也可以干净地丢弃。

**Q2：绑定任务到 worktree 为什么不改任务状态？**

绑定只是说"这个任务要在这个目录下做"，不代表有人开始做了。任务还是 `pending`，等队友 idle 扫看板认领，认领了才变 `in_progress`。这样 Lead 可以提前准备好任务和 worktree，队友空闲了自然认领。

**Q3：remove_worktree 为什么默认拒绝有改动的 worktree？**

防止队友的工作成果被误删。队友可能做了很多改动但还没 commit，如果直接删掉就全丢了。默认拒绝强迫调用者显式确认 `discard_changes=True`，相当于"我知道会丢失改动"的二次确认。

**Q4：每个队友的 `wt_ctx` 为什么定义在 `run()` 函数内部，而不是全局变量？**

每个队友线程有自己的 `run()` 函数闭包，`wt_ctx` 定义在里面，天然是线程私有的——alice 切换到 `db-setup`，不会影响 bob 的 `wt_ctx`。如果用全局变量，两个线程同时修改会互相覆盖，还需要加锁。

---

## 十一、下一步：Day 20 — s19 MCP Plugin + 综合收尾

Agent 团队能在隔离的工作空间中自组织了。但 Agent 的能力受限于我们给它写的工具。

s19 MCP Plugin → 给 Agent 装一个插件系统，外部工具通过标准协议接入。
s20 综合收尾 → 把这个项目和 YOLOv8 制动片检测项目结合，做成完整的制动片检测 Agent Harness。