

## 需求

每当遥控器右拨杆拨到 `UP`，机器人开始按顺序发布巡航点，每个点停留 5 秒后切换到下一个；拨杆离开 `UP` 则停止巡航。

---

## 为什么用协线程？

这个需求天然是"等待 → 执行 → 等待"的序列结构。如果用回调或状态机实现，逻辑会分散在多个函数里。Lua 的协线程允许我们把它写成**看起来像同步的顺序代码**，但实际上不阻塞 C++ 帧循环。

---

## api 与 blackboard

C++ 每帧做两件事：把传感器数据写入 Lua 的 `blackboard` 表，然后调用 `on_tick()` 推进 Lua 逻辑。

```
C++ update()
  ├─ lua_sync()   → 把拨杆状态、时间戳等写入 blackboard
  └─ lua_tick()   → 调用 on_tick()，驱动协线程调度器
```

Lua 通过 `blackboard` 读取状态，通过 `api` 向 C++ 发出命令：

```lua
blackboard.getter.rswitch()        -- 读取右拨杆状态，返回 "UP" / "DOWN" 等
api.apply_navigation_goal(x, y)    -- 发布导航目标点
```

`api` 的函数体由 C++ 在启动时注入，Lua 侧只需按签名调用：

```cpp
// component.cc
api.set_function("apply_navigation_goal", [this](double x, double y) {
    publish_navigation_goal(x, y);
});
```

---

## Lua 协线程基础

Lua 的协线程通过 `coroutine.create` 创建，`coroutine.resume` 启动/恢复，`coroutine.yield` 主动挂起并将控制权交还给调用者。

```lua
local co = coroutine.create(function()
    print("A")
    coroutine.yield()   -- 挂起，控制权回到外部
    print("B")
end)

coroutine.resume(co)   -- 打印 A，然后挂起
coroutine.resume(co)   -- 继续，打印 B
```

`resume` 和 `yield` 之间可以传递值：

```lua
local co = coroutine.create(function()
    local val = coroutine.yield("first yield")   -- yield 传出 "first yield"
    print("got:", val)                           -- resume 传入的值
end)

local ok, out = coroutine.resume(co)   -- ok=true, out="first yield"
coroutine.resume(co, "hello")          -- 打印 got: hello
```

---

## 调度器：让协线程配合帧循环工作

直接管理协线程繁琐，项目封装了一个 `Scheduler`。核心约定是：**协线程 yield 时携带一个谓词函数，告诉调度器"何时可以再次 resume 我"。**

```lua
-- scheduler.lua（简化）
function scheduler:spin_once()
    for _, task in ipairs(self.tasks) do
        if task.resume_request() then
            local ok, request = coroutine.resume(task.thread)
            if request ~= nil then
                task.resume_request = request.resume_request  -- 更新谓词
            end
        end
    end
end
```

每帧 `on_tick()` 调用一次 `scheduler:spin_once()`，调度器遍历所有任务，谓词返回 `true` 就 resume，否则跳过。

---

## 三个挂起原语

基于这个约定，`request` 对象封装了三种常用的挂起方式：

**`request:yield()`** — 让出当前帧，下帧立即恢复

```lua
coroutine.yield {
    resume_request = function() return true end
}
```

**`request:sleep(seconds)`** — 等待指定秒数

```lua
local deadline = clock:now() + seconds
coroutine.yield {
    resume_request = function()
        return clock:now() >= deadline
    end,
}
```

**`request:wait_until { monitor }`** — 等待条件成立

```lua
coroutine.yield {
    resume_request = function()
        return args.monitor() or clock:now() >= deadline
    end,
}
```

`clock:now()` 返回 C++ 每帧同步进来的 ROS 时间戳，不是系统时钟。

---

## 实现巡航任务

有了以上工具，巡航逻辑可以直接写成顺序代码：

```lua
scheduler:append_task(function()
    local goal_index = 1
    while true do
        -- 等待拨杆拨到 UP
        request:wait_until {
            monitor = function()
                return blackboard.getter.rswitch() == "UP"
            end,
        }

        -- 开始巡航：依次发送每个目标点，每次间隔 5 秒
        goal_index = 1
        while blackboard.getter.rswitch() == "UP" do
            set_goal(patrol_goals[goal_index])
            cache:send_goal()                            -- 内部调用 api.apply_navigation_goal
            goal_index = goal_index % #patrol_goals + 1
            request:sleep(5)
        end
        -- 拨杆离开 UP，回到外层循环继续等待
    end
end)
```

每次遇到 `wait_until` / `sleep`，协线程立刻 yield，把控制权还给 C++ 帧循环；条件满足后的下一帧，调度器自动将它 resume，从挂起的位置继续执行。整个过程对帧循环零阻塞。