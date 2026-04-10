C++ 每帧做两件事：

```
update():
  ① lua_sync()  — 把传感器数据写入 Lua 的 blackboard 表
  ② lua_tick()  — 调用 Lua 的 on_tick()，推进所有协线程
```

Lua 侧通过 `api` 表向 C++ 发出命令。`api.lua` 中有默认的打印桩，C++ 启动时用真实实现覆盖它：

```cpp
// component.cc
api.set_function("apply_navigation_goal", [this](double x, double y) {
    publish_navigation_goal(x, y);  // 发布 ROS goal
});
```

Lua 直接调用即可，无需关心底层：

```lua
api.apply_navigation_goal(2.0, 0.0)
```

---

## 协线程调度器

### 核心思路

调度器管理一批协线程任务，每帧调用一次 `spin_once()`，对每个任务询问"**现在可以唤醒吗？**"，可以就 resume，不可以就跳过。

每个任务对应一个协线程，以及一个**谓词函数** `resume_request`：

```lua
-- scheduler.lua
local task = {
    thread         = coroutine.create(fn),
    resume_request = function() return true end,  -- 默认立即可 resume
}
```

`spin_once()` 的逻辑：

```lua
function scheduler:spin_once()
    for _, task in ipairs(details.tasks) do
        if task.resume_request() then
            -- resume，协线程运行直到下一次 yield
            local ok, request = coroutine.resume(task.thread)
            -- 协线程 yield 时携带新的 resume_request
            if request ~= nil then
                task.resume_request = request.resume_request
            end
        end
    end
end
```

**约定**：协线程通过 `coroutine.yield { resume_request = fn }` 将"下次何时唤醒"的条件交给调度器，调度器每帧轮询这个条件。

---

## 三种挂起原语

### `request:yield()` — 让出一帧

```lua
function scheduler_request:yield()
    coroutine.yield {
        resume_request = function() return true end
    }
end
```

下一帧立即恢复，用于主动让出 CPU。

---

### `request:sleep(seconds)` — 定时挂起

```lua
function scheduler_request:sleep(seconds)
    local deadline = clock:now() + seconds
    coroutine.yield {
        resume_request = function()
            return clock:now() >= deadline
        end,
    }
end
```

`clock:now()` 返回 C++ 每帧同步进来的 ROS 时间戳，不是挂钟时间。协线程 yield 后，调度器每帧检查 deadline，到时间才 resume。

---

### `request:wait_until(args)` — 条件等待

```lua
function scheduler_request:wait_until(args)
    local deadline = clock:now() + (args.timeout or math.huge)
    coroutine.yield {
        resume_request = function()
            return args.monitor() or clock:now() >= deadline
        end,
    }
    return clock:now() > deadline  -- 返回值：是否超时
end
```

每帧轮询 `monitor()` 函数，条件成立（或超时）才恢复。

---

## 完整示例：巡逻任务

```lua
-- main.lua
scheduler:append_task(function()
    local goal_index = 1
    while true do
        -- 阻塞：等到右拨杆拨到 "UP"
        request:wait_until {
            monitor = function()
                return blackboard.getter.rswitch() == "UP"
            end,
        }

        -- 拨杆在 "UP"：循环发送巡逻点，每次间隔 5 秒
        goal_index = 1
        while blackboard.getter.rswitch() == "UP" do
            set_goal(patrol_goals[goal_index])
            cache:send_goal()
            goal_index = goal_index % #patrol_goals + 1
            request:sleep(5)
        end
        -- 拨杆离开 "UP"，回到外层循环等待下次触发
    end
end)
```

这段代码看起来像同步阻塞代码，实际上每次 `wait_until` / `sleep` 都立即通过 `coroutine.yield` 将控制权还给 C++ 帧循环，不会阻塞任何线程。

执行时序：

```
每帧 spin_once()
  │
  ├─ wait_until 谓词 = false → 跳过，不 resume
  ├─ wait_until 谓词 = false → 跳过
  │   ...
  ├─ rswitch 变为 "UP" → 谓词 = true → resume
  │     发送 patrol_goals[1]，执行 sleep(5) → yield
  ├─ sleep deadline 未到 → 跳过
  │   ...
  └─ 5 秒后 deadline 到 → resume
        发送 patrol_goals[2]，执行 sleep(5) → yield
        ...
```