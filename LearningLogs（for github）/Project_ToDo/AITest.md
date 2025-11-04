## **测试数据设计维度**

1. **正常数据**

   * 多个任务组，不同 ProjectId
   * 每个任务组含多个任务
2. **空数据**

   * 该项目下没有任务组
3. **单个任务组**

   * 只有一个任务组，任务为空
4. **管理员权限**

   * 当前用户是项目管理员
5. **非管理员权限**

   * 当前用户是普通成员
6. **非法项目 ID**

   * 项目 ID 不存在
7. **用户未登录**

   * 无法获取 `UserId`
8. **数据异常**

   * 数据库中 TaskGroup 的 `ProjectId` 混乱（用于测试过滤逻辑）

---

## **更丰富的测试数据生成（xUnit + InMemoryDatabase）**

```csharp
using System.Collections.Generic;
using System.Linq;
using System.Security.Claims;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Identity;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.EntityFrameworkCore;
using Moq;
using ToDo.Context;
using ToDo.Entities;
using ToDo.Razor.Pages.TaskGroups;
using Xunit;

public class TaskGroupsIndexTests
{
    private ApplicationDbContext GetDbContext(string dbName)
    {
        var options = new DbContextOptionsBuilder<ApplicationDbContext>()
            .UseInMemoryDatabase(databaseName: dbName)
            .Options;
        return new ApplicationDbContext(options);
    }

    private void SeedTestData(ApplicationDbContext context)
    {
        // 项目
        var projects = new List<Project>
        {
            new Project { Id = 1, Name = "项目A" },
            new Project { Id = 2, Name = "项目B" }
        };
        context.Projects.AddRange(projects);

        // 项目成员
        var projectUsers = new List<ProjectUser>
        {
            new ProjectUser { ProjectId = 1, UserId = 101, IsProjectAdmin = true, ProjectRole = 0 }, // 管理员
            new ProjectUser { ProjectId = 1, UserId = 102, IsProjectAdmin = false, ProjectRole = 1 }, // 普通成员
            new ProjectUser { ProjectId = 2, UserId = 101, IsProjectAdmin = false, ProjectRole = 1 }
        };
        context.ProjectUsers.AddRange(projectUsers);

        // 任务组
        var taskGroups = new List<TaskGroup>
        {
            new TaskGroup { Id = 1, ProjectId = 1, Name = "任务组1", CreatedAt = DateTime.Now, UpdatedAt = DateTime.Now },
            new TaskGroup { Id = 2, ProjectId = 1, Name = "任务组2", CreatedAt = DateTime.Now, UpdatedAt = DateTime.Now },
            new TaskGroup { Id = 3, ProjectId = 2, Name = "任务组B1", CreatedAt = DateTime.Now, UpdatedAt = DateTime.Now }
        };
        context.TaskGroups.AddRange(taskGroups);

        context.SaveChanges();
    }

    private IndexModel CreatePageModel(ApplicationDbContext context, int userId)
    {
        var store = new Mock<IUserStore<ApplicationUser>>();
        var userManager = new Mock<UserManager<ApplicationUser>>(store.Object, null, null, null, null, null, null, null, null);

        var model = new IndexModel(context, userManager.Object)
        {
            PageContext = new PageContext
            {
                HttpContext = new DefaultHttpContext
                {
                    User = new ClaimsPrincipal(new ClaimsIdentity(new[]
                    {
                        new Claim(ClaimTypes.NameIdentifier, userId.ToString())
                    }))
                }
            }
        };

        return model;
    }

    [Fact]
    public async Task OnGetAsync_AdminUser_ShouldLoadCorrectTaskGroups()
    {
        var context = GetDbContext(nameof(OnGetAsync_AdminUser_ShouldLoadCorrectTaskGroups));
        SeedTestData(context);
        var model = CreatePageModel(context, 101);

        await model.OnGetAsync(1);

        Assert.True(model.IsProjectAdmin);
        Assert.Equal(2, model.TaskGroups.Count);
    }

    [Fact]
    public async Task OnGetAsync_NormalUser_ShouldLoadCorrectTaskGroups()
    {
        var context = GetDbContext(nameof(OnGetAsync_NormalUser_ShouldLoadCorrectTaskGroups));
        SeedTestData(context);
        var model = CreatePageModel(context, 102);

        await model.OnGetAsync(1);

        Assert.False(model.IsProjectAdmin);
        Assert.Equal(2, model.TaskGroups.Count);
    }

    [Fact]
    public async Task OnGetAsync_NoTaskGroups_ShouldReturnEmptyList()
    {
        var context = GetDbContext(nameof(OnGetAsync_NoTaskGroups));
        // 只创建项目，不创建任务组
        context.Projects.Add(new Project { Id = 3, Name = "空项目" });
        context.ProjectUsers.Add(new ProjectUser { ProjectId = 3, UserId = 101, IsProjectAdmin = true });
        context.SaveChanges();

        var model = CreatePageModel(context, 101);

        await model.OnGetAsync(3);

        Assert.Empty(model.TaskGroups);
        Assert.True(model.IsProjectAdmin);
    }

    [Fact]
    public async Task OnGetAsync_InvalidProjectId_ShouldReturnEmptyList()
    {
        var context = GetDbContext(nameof(OnGetAsync_InvalidProjectId));
        SeedTestData(context);
        var model = CreatePageModel(context, 101);

        await model.OnGetAsync(999); // 不存在的项目

        Assert.Empty(model.TaskGroups);
        Assert.False(model.IsProjectAdmin);
    }

    [Fact]
    public async Task OnGetAsync_NoLoginUser_ShouldNotBeAdmin()
    {
        var context = GetDbContext(nameof(OnGetAsync_NoLoginUser));
        SeedTestData(context);

        var store = new Mock<IUserStore<ApplicationUser>>();
        var userManager = new Mock<UserManager<ApplicationUser>>(store.Object, null, null, null, null, null, null, null, null);

        var model = new IndexModel(context, userManager.Object)
        {
            PageContext = new PageContext
            {
                HttpContext = new DefaultHttpContext() // 没有用户信息
            }
        };

        await model.OnGetAsync(1);

        Assert.False(model.IsProjectAdmin);
    }
}
```