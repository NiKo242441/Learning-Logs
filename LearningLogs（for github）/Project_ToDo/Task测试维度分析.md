# 一、总体测试策略（简短）

* **PageModel 级别**：直接测试 `OnGetAsync` / `OnPostAsync` 等——用 InMemory DB 或 Mock DbContext。
* **隔离依赖**：用 `Microsoft.EntityFrameworkCore.InMemory` 做集成式测试；对 `UserManager` 用 Moq。
* **并发/上下文安全**：每个测试用独立 DbContext 实例（或 IDbContextFactory 创建），避免跨测试共享同一个上下文。
* **分层优先级**：先写高优先级（权限/数据正确性/主要路径），再补充中低优先级（边界/并发/性能）。

---

# 二、测试用例清单（按场景分组，优先实现前 1–2 列）

## A. TaskGroups.IndexModel（加载列表 + 权限）

1. **OnGet\_LoadsTaskGroupsAndSetsAdminFlag**

   * 目标：`IndexModel.OnGetAsync(projectId)`
   * 类型：集成
   * 准备：InMemory DB，插入若干 TaskGroup（projectId=1）和 ProjectUser（UserId=123，IsProjectAdmin=true）
   * 步骤：模拟 UserId=123，调用 OnGetAsync(1)
   * 期望：`TaskGroups` 非空且数量正确，`IsProjectAdmin == true`，`CurrentProjectId == 1`
   * 优先级：高

2. **OnGet\_NoProjectId\_RedirectOrShowMessage**

   * 目标：OnGetAsync(0 或 未提供)
   * 类型：单元/集成
   * 准备：不传 projectId 或 传 0
   * 步骤：调用 OnGetAsync(0)
   * 期望：页面显示“请选择项目”或重定向到项目列表，并且 `TaskGroups` 为空
   * 优先级：高

3. **OnGet\_UserNotAdmin\_HidesCreateButtonFlag**

   * 目标：OnGetAsync，ProjectUser 存在但非管理员
   * 期望：`IsProjectAdmin == false`，任务组仍加载
   * 优先级：高

4. **OnGet\_NoTaskGroups\_ReturnsEmptyList**

   * 目标：OnGetAsync 有效 projectId 但无 TaskGroup
   * 期望：`TaskGroups.Count == 0`，页面可优雅显示“无数据”提示
   * 优先级：中

5. **OnGet\_DbFailure\_ThrowsOrHandled**

   * 目标：DB 抛异常（模拟抛出）
   * 期望：PageModel 异常被捕获并写入 TempData/日志或抛出明确 exception
   * 优先级：中

## B. Task/EditModel（创建/编辑任务）

6. **OnGet\_NewTaskWithoutLogin\_ReturnsUnauthorized**

   * 目标：`EditModel.OnGetAsync(id=null)` 且无 UserId
   * 期望：返回 `Unauthorized()` 或相应处理
   * 优先级：高

7. **OnGet\_EditExistingTask\_LoadsTaskAndUserList**

   * 目标：OnGetAsync(id) 正常路径
   * 准备：插入 ToDoTask、TaskGroup（含 ProjectUsers 的用户列表）
   * 期望：`Task` 被加载，`UserList` 以 project users 填充，`ProjectId` 正确赋值
   * 优先级：高

8. **OnPost\_CreateTask\_ValidModel\_SavesNewTask**

   * 目标：OnPostAsync 创建新任务（Task.Id==0）
   * 准备：模型合法，Task.GroupId 对应存在 TaskGroup
   * 步骤：调用 OnPostAsync
   * 期望：数据库新增记录，时间戳 (`CreatedAt`, `UpdatedAt`) 设置，重定向到 Index 或 ReturnPage
   * 优先级：高

9. **OnPost\_EditTask\_ValidModel\_UpdatesTask**

   * 目标：编辑已存在任务（Id!=0）
   * 期望：`UpdatedAt` 更新，字段变更持久化，返回重定向
   * 优先级：高

10. **OnPost\_InvalidModelState\_ReturnsPageWithErrors**

    * 目标：ModelState 无效（例如必填项缺失）
    * 期望：不保存数据，重新加载 `GroupList`、`UserList`，返回 Page() 并显示 ModelState 错误
    * 优先级：高

11. **OnPost\_TaskGroupNotFound\_ShowsError**

    * 目标：Task.GroupId 指向不存在的 TaskGroup
    * 期望：`ModelState.AddModelError`，不保存并返回 Page()
    * 优先级：高

12. **OnPost\_DbSaveFails\_HandlesException**

    * 目标：SaveChangesAsync 抛异常（模拟）
    * 期望：优雅处理（返回页面并记录错误/TempData 报错），不崩溃
    * 优先级：中

## C. 权限相关（前端 & 后端）

13. **UI\_HideCreateButtonsForNonAdmin**

    * 目标：Razor 视图根据 `IsProjectAdmin` 隐藏按钮
    * 类型：单元（Razor 视图渲染断言）/集成
    * 期望：`IsProjectAdmin=false` 时 Button 不出现在渲染输出里
    * 优先级：高

14. **Backend\_RejectCreateIfNotAdmin**

    * 目标：即使前端隐藏，后端仍应校验权限（OnPost）
    * 期望：非管理员尝试创建任务或任务组，应返回 `Forbid()` 或 403，并不保存数据
    * 优先级：高

15. **AdminRoleVariants\_BothIsProjectAdminAndRoleWork**

    * 目标：测试 `IsProjectAdmin` 和 `ProjectRole==0` 两种管理员标识都可授权
    * 优先级：中

## D. 验证/边界条件

16. **Task\_TitleLength\_MaxLengthValidation**

    * 目标：超过最大长度时返回错误
    * 优先级：中

17. **Task\_NullRequiredFields\_ValidationErrors**

    * 目标：必填字段为空触发 ModelState 错误
    * 优先级：中

18. **TaskDates\_DueDateBeforeCreated\_RejectOrWarn**

    * 目标：到期日早于创建日期的处理（如果有业务规则）
    * 优先级：中

19. **TaskGroup\_NameUniqueConstraint**

    * 目标：同一项目中重复任务组名称应被拒绝或 handled
    * 优先级：中

## E. 数据完整性与关联

20. **Task\_AssignedUserNotInProject\_Reject**

    * 目标：给任务分配不属于当前 Project 的用户应被拒绝
    * 优先级：中

21. **DeletingTaskGroup\_WithTasks\_Behavior**

    * 目标：删除任务组时如何处理其任务（cascade / prevent）
    * 优先级：低（但重要，视实现）

22. **ProjectIdPropagation\_OnTaskCreate**

    * 目标：根据 GroupId 自动推断并设置 Task.ProjectId
    * 优先级：高

## F. 并发与事务

23. **Concurrent\_SaveChanges\_NoDbContextConcurrency**

    * 目标：模拟并发请求，确保 DbContext 不被多线程并发使用（测试项目使用 IDbContextFactory）
    * 优先级：中

24. **Concurrent\_Edit\_ConflictHandling**

    * 目标：两个并发编辑导致覆盖，测试乐观并发
    * 优先级：低/中

## G. 安全 & 注入

25. **XSS\_Encoding\_TaskGroupNameRendering**

    * 目标：如果 TaskGroup 名含 HTML，应在视图中被正确编码，不执行脚本
    * 优先级：低

26. **SQLInjection\_SafeQueries**

    * 目标：输入特殊字符不会造成异常或注入（EF Core 参数化通常安全）
    * 优先级：低

## H. 日志/审计/通知（如果适用）

27. **ChangeLog\_CreatedOnTaskCreate**

    * 目标：创建任务时是否插入变更日志（ChangeLog）记录并关联 Task/Project
    * 优先级：低/中

28. **MeetingMinutesOrReports\_Integration**（若有关联功能）

    * 目标：创建 Task 时是否触发相关周报/会议纪要更新（若存在）
    * 优先级：低

---

# 三、常用测试数据

* ProjectId: `1`
* Admin UserId: `123` （IsProjectAdmin = true 或 ProjectRole = 0）
* NonAdmin UserId: `456`（IsProjectAdmin = false, ProjectRole != 0）
* TaskGroup: `{ Id=1, Name="组1", ProjectId=1 }`
* Task: `{ Id=1, Title="任务1", GroupId=1, ProjectId=1 }`

---

# 四、示例 xUnit 测试模板（4 个）

## 1) OnGetAsync\_ShouldLoadTaskGroupsAndCheckAdmin（示例）

```csharp
using Xunit;
using Moq;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.EntityFrameworkCore;
using System.Security.Claims;
using System.Threading.Tasks;
using ToDo.Context;
using ToDo.Entities;
using ToDo.Razor.Pages.TaskGroups;

public class TaskGroupsPageTests
{
    [Fact]
    public async Task OnGetAsync_ShouldLoadTaskGroupsAndCheckAdmin()
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: "TestDb_TaskGroups_01")
            .Options;

        // Seed data
        using (var context = new ApplicationDbContext(options))
        {
            context.TaskGroups.Add(new TaskGroup { Id = 1, Name = "测试组1", ProjectId = 1, CreatedAt = System.DateTime.Now, UpdatedAt = System.DateTime.Now });
            context.ProjectUsers.Add(new ProjectUser { ProjectId = 1, UserId = 123, IsProjectAdmin = true, ProjectRole = 0 });
            context.SaveChanges();
        }

        // Mock UserManager (not used heavily here)
        var mockUserManager = new Mock<UserManager<ApplicationUser>>(
            Mock.Of<IUserStore<ApplicationUser>>(), null, null, null, null, null, null, null, null);

        // Test execution
        using (var context = new ApplicationDbContext(options))
        {
            var pageModel = new IndexModel(context, mockUserManager.Object);

            var user = new ClaimsPrincipal(new ClaimsIdentity(new[] { new Claim(ClaimTypes.NameIdentifier, "123") }, "test"));
            pageModel.PageContext = new PageContext { HttpContext = new DefaultHttpContext { User = user } };

            await pageModel.OnGetAsync(1);

            Assert.Single(pageModel.TaskGroups);
            Assert.True(pageModel.IsProjectAdmin);
            Assert.Equal(1, pageModel.CurrentProjectId);
        }
    }
}
```

## 2) OnGet\_NoProjectId\_ShowsPrompt（示例）

```csharp
[Fact]
public async Task OnGet_NoProjectId_ShouldRedirectOrShowMessage()
{
    var options = new DbContextOptionsBuilder<ApplicationDbContext>()
        .UseInMemoryDatabase(databaseName: "TestDb_TaskGroups_02")
        .Options;

    using (var context = new ApplicationDbContext(options))
    {
        var mockUserManager = new Mock<UserManager<ApplicationUser>>(
            Mock.Of<IUserStore<ApplicationUser>>(), null, null, null, null, null, null, null, null);

        var pageModel = new IndexModel(context, mockUserManager.Object);
        var ex = await Record.ExceptionAsync(() => pageModel.OnGetAsync(0));

        Assert.Null(ex);
        Assert.Empty(pageModel.TaskGroups);
    }
}
```

## 3) EditModel\_OnPost\_CreateTask\_SavesToDb（示例）

```csharp
using ToDo.Razor.Pages.Tasks;
using Microsoft.AspNetCore.Mvc;
using System;

[Fact]
public async Task OnPostAsync_CreateNewTask_SavesTask()
{
    var options = new DbContextOptionsBuilder<ApplicationDbContext>()
        .UseInMemoryDatabase(databaseName: "TestDb_CreateTask_01")
        .Options;

    // seed TaskGroup (with project)
    using (var ctx = new ApplicationDbContext(options))
    {
        ctx.TaskGroups.Add(new TaskGroup { Id = 1, ProjectId = 1, Name = "G", CreatedAt = DateTime.Now, UpdatedAt = DateTime.Now });
        ctx.SaveChanges();
    }

    using (var ctx = new ApplicationDbContext(options))
    {
        var mockUserManager = new Mock<UserManager<ApplicationUser>>(
            Mock.Of<IUserStore<ApplicationUser>>(), null, null, null, null, null, null, null, null);

        var pageModel = new EditModel(ctx, mockUserManager.Object);
        var user = new ClaimsPrincipal(new ClaimsIdentity(new[] { new Claim(ClaimTypes.NameIdentifier, "123") }, "test"));
        pageModel.PageContext = new PageContext { HttpContext = new DefaultHttpContext { User = user } };

        pageModel.Task = new ToDoTask { Id = 0, Title = "新任务", GroupId = 1 };

        var result = await pageModel.OnPostAsync();
        Assert.IsType<RedirectToPageResult>(result);

        // verify saved
        var saved = await ctx.ToDoTasks.FirstOrDefaultAsync(t => t.Title == "新任务");
        Assert.NotNull(saved);
        Assert.Equal(1, saved.ProjectId); // ProjectId propagated from group
    }
}
```

## 4) EditModel\_OnPost\_InvalidModel\_ReturnsPage（示例）

```csharp
[Fact]
public async Task OnPostAsync_InvalidModel_ReturnsPage()
{
    var options = new DbContextOptionsBuilder<ApplicationDbContext>()
        .UseInMemoryDatabase(databaseName: "TestDb_CreateTask_Invalid_01")
        .Options;

    using (var ctx = new ApplicationDbContext(options))
    {
        var mockUserManager = new Mock<UserManager<ApplicationUser>>(
            Mock.Of<IUserStore<ApplicationUser>>(), null, null, null, null, null, null, null, null);

        var pageModel = new EditModel(ctx, mockUserManager.Object);
        pageModel.ModelState.AddModelError("Title", "Required");

        var result = await pageModel.OnPostAsync();
        Assert.IsType<PageResult>(result);
    }
}
```

---

# 五、测试工具 & 公用方法建议（代码片段）

* **生成唯一 InMemory DB 名称** 避免测试间冲突：

```csharp
string dbName = Guid.NewGuid().ToString();
var options = new DbContextOptionsBuilder<ApplicationDbContext>()
    .UseInMemoryDatabase(dbName)
    .Options;
```

* **方便创建 ClaimsPrincipal**：

```csharp
ClaimsPrincipal CreateUser(int userId)
    => new ClaimsPrincipal(new ClaimsIdentity(new[] { new Claim(ClaimTypes.NameIdentifier, userId.ToString()) }, "test"));
```

* **Mock UserManager**（复用）：

```csharp
Mock<UserManager<ApplicationUser>> CreateMockUserManager()
{
    return new Mock<UserManager<ApplicationUser>>(
        Mock.Of<IUserStore<ApplicationUser>>(), null, null, null, null, null, null, null, null);
}
```

---

# 六、按优先级建议的实现顺序（快速落地）

1. 权限相关（后端 + 前端）：用例 1、3、14、13
2. 关键流程：Task 创建/编辑 成功/失败：用例 8、9、10、11
3. 边界验证：必填/长度/唯一性：用例 16–19
4. 并发与事务（如需要）：用例 23–24
5. 日志/审计/安全：用例 25–28
