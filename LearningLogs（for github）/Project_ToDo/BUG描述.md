
**问题描述（Bug 描述）**：

在创建任务时，如果指定的任务分组 (`Task.GroupId`) 不存在，程序仍然会尝试将任务添加到数据库中。虽然在生产环境中这种情况不常发生，但在单元测试或异常输入场景下会导致逻辑不一致和潜在的数据错误。

**复现步骤**：

1. 提交一个新任务，并设置 `Task.GroupId` 为数据库中不存在的分组 ID。
2. 调用 `OnPostAsync()` 方法。
3. 观察到任务仍被添加到 `_dbcontext.ToDoTasks`，且没有触发错误提示。

**预期行为**：

* 当 `Task.GroupId` 不存在时，任务不应被添加到数据库，并且应提示“无法找到对应的任务分组”。

**实际行为**：

* 任务仍被添加到数据库中，违反逻辑约束。

**修复方法**：

* 在新增任务逻辑中，增加判断：仅在 `taskGroup != null` 时执行 `_dbcontext.ToDoTasks.Add(Task)`。
* 在分组不存在时，通过 `ModelState.AddModelError()` 或 `TempData["EditMessage"]` 提示错误，并阻止任务入库。

---

### 问题概述

在 `IndexModel.OnGetAsync(int? projectId, int? id)` 方法中，代码假设当前用户一定存在于项目的用户列表中，并直接访问 `projectUser.IsProjectAdmin` 等属性。但在单元测试或边界条件下，如果当前用户不在该项目中，`projectUser` 为 `null`，访问其属性会抛出 `NullReferenceException`。

### 发生原因

1. `HttpContext.User` 存在，但用户未加入 `ProjectUsers` 表。
2. 代码未对 `projectUser` 做 null 检查。
3. 单元测试环境模拟了“用户不存在于项目中”的情况，触发了异常。

### 影响范围

* 在真实生产环境中，如果用户总是在项目中，则不会触发异常。
* 在单元测试或异常/边界条件下，可能会导致 `NullReferenceException`。

### 类型

* 边界条件处理不足（防御性不够），属于潜在风险，而非典型功能 bug。

### 解决方式

* 对 `projectUser` 做 null 检查：

```csharp
ProjectRole = projectUser != null && (projectUser.IsProjectAdmin || projectUser.ProjectRole == 0);
```

* 或在 `null` 情况下直接将 `ProjectRole = false`，确保代码在任何情况下都不会抛异常。

> 当用户未登录或用户不在当前项目中时，`OnGetAsync` 方法未对 `projectUser` 做 null 检查，访问其属性会触发 NullReferenceException。已通过防御式修改，将 ProjectRole 默认设置为 false 来解决该问题。


