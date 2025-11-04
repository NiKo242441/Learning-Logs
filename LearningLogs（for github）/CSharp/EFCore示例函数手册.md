# EF Core 示例函数手册

> 快速参考手册，用于常见的数据库操作（基于 C# 和 EF Core）

---

## 🏗️ 基础配置

```csharp
public class ApplicationDbContext : DbContext
{
    public DbSet<User> Users { get; set; }
    public DbSet<Task> Tasks { get; set; }

    public ApplicationDbContext(DbContextOptions<ApplicationDbContext> options)
        : base(options) { }
}
```

---

## 🟢 添加数据（Create）

```csharp
var user = new User { Name = "Alice" };
_context.Users.Add(user);
await _context.SaveChangesAsync();
```

---

## 🟡 查询数据（Read）

### 查询所有

```csharp
var users = await _context.Users.ToListAsync();
```

### 查询条件

```csharp
var user = await _context.Users.FirstOrDefaultAsync(u => u.Id == 1);
```

### 查询带导航属性

```csharp
var user = await _context.Users
    .Include(u => u.Tasks)
    .FirstOrDefaultAsync(u => u.Id == 1);
```

---

## 🔵 修改数据（Update）

```csharp
var user = await _context.Users.FindAsync(1);
if (user != null)
{
    user.Name = "Bob";
    await _context.SaveChangesAsync();
}
```

---

## 🔴 删除数据（Delete）

```csharp
var user = await _context.Users.FindAsync(1);
if (user != null)
{
    _context.Users.Remove(user);
    await _context.SaveChangesAsync();
}
```

---

## 🧩 关联查询（多对多 / 一对多）

### 查询用户的任务列表

```csharp
var userWithTasks = await _context.Users
    .Include(u => u.Tasks)
    .FirstOrDefaultAsync(u => u.Id == 1);
```

### 查询任务的负责人

```csharp
var taskWithOwner = await _context.Tasks
    .Include(t => t.Owner)
    .FirstOrDefaultAsync(t => t.Id == 2);
```

---

## 🛠️ 迁移命令

```bash
# 添加初始迁移
dotnet ef migrations add InitialCreate

# 更新数据库
dotnet ef database update

# 查看迁移状态
dotnet ef migrations list
```

---

## ⚙️ Raw SQL 执行

```csharp
var users = await _context.Users
    .FromSqlRaw("SELECT * FROM Users WHERE Name = {0}", "Alice")
    .ToListAsync();
```

---

## 📌 其他小技巧

### 判断是否存在

```csharp
bool exists = await _context.Users.AnyAsync(u => u.Name == "Alice");
```

### 统计数量

```csharp
int count = await _context.Tasks.CountAsync(t => t.IsCompleted);
```

---

## 📚 备注

* 所有异步方法推荐加上 `await`
* 别忘了 `using Microsoft.EntityFrameworkCore;`
* 操作完成后都要 `SaveChanges()` 或 `SaveChangesAsync()`

---

