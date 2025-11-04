# 📝 C# 单元测试学习笔记

---

## 创建测试项目

1. 在 Visual Studio 中：  
   - 右键解决方案 → **添加** → **新建项目**  
   - 搜索并选择 **xUnit Test Project**（或其他框架）  
   - 命名如 `ToDo.Test`，方便区分  

2. 添加对主项目的引用：  
   - 右键测试项目 → **添加** → **项目引用**  
   - 选择主项目（如 `EFCoreDemo`）  

---

## 编写测试方法

- 📝 测试方法需要添加框架特性标记，如 xUnit 的 `[Fact]`  

示例：

```csharp
using Xunit;

public class SampleTests
{
    [Fact]
    public void TestTrueIsTrue()
    {
        Assert.True(true);
    }
}
````

* 异步测试支持 async：

```csharp
[Fact]
public async Task TestAsyncMethod()
{
    var result = await SomeAsyncMethod();
    Assert.NotNull(result);
}
```

---

## 测试中日志输出

* ⚠️ **Console.WriteLine** 的输出不会显示在 Visual Studio 测试资源管理器
* xUnit 通过 `ITestOutputHelper` 提供日志功能

示例：

```csharp
using Xunit;
using Xunit.Abstractions;

public class SampleTests
{
    private readonly ITestOutputHelper _output;

    public SampleTests(ITestOutputHelper output)
    {
        _output = output;
    }

    [Fact]
    public void TestWithOutput()
    {
        _output.WriteLine("测试日志输出示例");
        Assert.True(true);
    }
}
```

* 在测试资源管理器中，运行测试后，点击对应测试项，查看输出面板即可看到日志

---

## 运行测试的方法

### Visual Studio

* ▶️ 打开 **测试资源管理器**（菜单：测试 → 测试资源管理器）
* ▶️ 运行测试，观察**通过/失败**情况
* ▶️ 在资源管理器内点击测试项目查看日志输出

---

## 数据库相关测试注意事项

* 🏗 测试项目引用主项目，但不包含 EF Core 迁移
* 🏗 主项目负责数据库上下文和迁移管理
* 🧪 测试时建议使用 `InMemory` 数据库或独立测试数据库，避免破坏真实数据
* ⚙️ 连接字符串和配置应在测试项目中合理设置

---
