# CSharp语法手册

## 存储单位
> 1024=2^10 

***1Bit***(位)表示0或1(正好对于计算机硬件的基础存储单位)  
***1Byte***(字节)= 8bit  
***1KB***( Kilobyte，千字节)=1024B  
***1MB***( Megabyte，兆字节)=1024KB  
***1GB***( Gigabyte，吉字节，干兆)=1024MB  
***1TB***( Trillionbyte，万亿字节，太字节)=1024GB

## ✨ 基础语法

### 类型

| 类型     | 大小 | 范围                                      | 说明                          | 示例                 |
|----------|------|-------------------------------------------|-------------------------------|----------------------|
| `int`    | 4B   | -2,147,483,648 到 2,147,483,647          | 有符号整数，可以是负数        | `int valInt = -5;`   |
| `uint`   | 4B   | 0 到 4,294,967,295                        | 无符号整数，仅非负整数        |                      |
| `float`  | 4B   | ±1.5×10⁻⁴⁵ 到 ±3.4×10³⁸                   | 精度：大约6-9位数字           | `float valFloat = 3.14f;` |
| `double` | 8B   | ±5.0×10⁻³²⁴ 到 ±1.7×10³⁰⁸                 | 精度：大约15-17位数字         |                      |
| `bool`   | 由编译器决定 | `true` 或 `false`                    | 布尔值                        | `bool valBool = false;` |
| `sbyte`  | 1B   | -128 到 127                               | 有符号8位整数                 |                      |
| `short`  | 2B   | -32,768 到 32,767                         | 有符号16位整数                |                      |
| `long`   | 8B   | -9,223,372,036,854,775,808 到 9,223,372,036,854,775,807 | 有符号64位整数 |                      |
| `ushort` | 2B   | 0 到 65,535                               | 无符号16位整数                |                      |
| `ulong`  | 8B   | 0 到 18,446,744,073,709,551,615           | 无符号64位整数                |                      |
| `char`   | 2B    |  |  存储单个 Unicode 字符（如 `'a'`, `'中'`）   |`char valChar = 'A';`|
| `string` | 动态  |                 | 由多个 `char` 组成的字符串 |`string valStr = "Hello, 中国";`|

> 说明：
- 浮点类型（`float`、`double`）的范围和精度为近似值。
- `bool` 的大小通常由编译器决定，通常为1字节。

---

### **字符串常用操作**
```csharp
string valStr = "Hello, NiKo";
// 基础操作
int length = valStr.Length;          // 长度：9（下标 0~8）
int index = valStr.IndexOf("lo");    // 查找子串位置：3（从 0 开始）
string strResult = valStr.Replace("Hello", "你好"); // 替换："你好, NiKo"
string subStr = valStr.Substring(6, 2); // 截取："NiKo"（从下标 6 开始，长度 4）

// 控制台输出
Console.WriteLine(strResult);        // 输出："你好, NiKo"
```

**关键点**：  
- **下标从 0 开始**，如 `"Hello"[0]` 是 `'H'`。  
- `Substring(startIndex, length)`：需指定起始下标和长度。  
- **字符串**定义后不可变（每次操作生成新字符串），常用方法如 `Substring`、`Replace`。

---

### **数组操作**
```csharp
int[] array = new int[10];  // 定义长度为 10 的 int 数组
array[0] = 3;               // 设置第 1 个元素（下标 0）
int intVal = array[3];      // 获取第 4 个元素

// 数组属性
int arrayLength = array.Length; // 数组长度：10
```

**规则**：  
- 数组下标 **从 0 开始**，最大下标为 `Length - 1`。  
- 初始化后长度固定，不可动态扩展（需用 `List<T>` 动态集合）。   

按需使用 `List<T>` 或 `StringBuilder` 处理动态数据或高频字符串拼接。

---

### 变量定义
```csharp
int a = 5;

string name = "张三";
string str1 = "Hello, " + "World"; // -> Hello, World

bool isDone = true;
````
> 字符串可通过`+`进行拼接，拼接后获得一个新的字符串
---
### 程序结构
```csharp
static void Main(string[] args)
{
    string name = Console.ReadLine();
    // string name = null; 赋空值 
    Console.WriteLine(name);
}
```
- Main：程序的入口
- Console.ReadLine()：相当于cout读取一整行
- Console.WriteLine()：输出语句，输出后自动换行
---
### 字符串格式化输出
```csharp
int age = 18;
string sex = '男';
Console.WriteLine("我的年龄是{0}, 性别是{1}", age, sex); // 我现在的年龄是18, 性别男
```
- `{0}`和`{1}`，`{2}`...充当占位符，相当于C的`%d`，有几个变量占位符就有几个
---
### 数据类型转换
#### 显示Convert转换
```
Convert.Toint32(age);       // 转int
Convert.ToString(age);      // 转string
Convert.ToSingle(age);      // 转单精度float
Convert.ToDouble(age);      // 转多精度double
····
```

#### 显示Parse转换
```
int.Parse(age);        // 转int
double.Parse(age);     // 转double
float.Parse(age);      // 转float
string.Parse(age);     // 转string

int.TryParse(age, out num);
/*
    如果转换成功赋值给num并返回true,
    转换失败不会赋值，返回false
*/
```

### 🪝 异常处理
```csharp
try
{
    // 可能出现异常的代码快
}
catch(ExceptionType e) // 捕获异常的类型，Exception是所有异常的父类
{
    // 捕获异常后的处理，比如输出异常信息
    Console.WriteLine(e.Message);
}
Console.WriteLine("捕获异常后不影响代码执行");
```
> 用try/catch包裹的代码出现错误后不会影响后续代码的执行

### 枚举 
```csharp
// 写在函数外
enum EnumName
{
    枚举项 = 1,  // 第一个枚举项默认从0开始，可更改
    枚举项, 
    枚举项, 
    枚举项       // 最后一个枚举项可以不写逗号
}
```

---

## 🧱 类与对象

```csharp
public class User
{
    public int Id { get; set; }
    public string Name { get; set; }

    public void SayHello() {
        Console.WriteLine($"Hi, I'm {Name}");
    }
}

User user = new User { Id = 1, Name = "小明" };
user.SayHello();
```

## 🧩 属性（Property）

```csharp
public string Title { get; set; }  // 自动属性
```

## 🧮 条件与循环

```csharp
if (a > 0) { ... } else { ... }

for (int i = 0; i < 10; i++) { ... }

while (a < 5) { ... }

foreach (var item in list) { ... }
```

## 📦 集合

```csharp
List<string> names = new List<string> { "Tom", "Jerry" };
Dictionary<int, string> dict = new Dictionary<int, string>();
```

## 🧠 Lambda 表达式（=>）

```csharp
users.Where(u => u.Id > 10)
     .Select(u => u.Name)
     .ToList();
```

## 🛠 方法与异步

```csharp
public int Add(int x, int y) {
    return x + y;
}

public async Task<List<User>> GetUsersAsync() {
    return await _context.Users.ToListAsync();
}
```

## 🎯 Null 处理运算符

```csharp
user?.Name             // 如果 user 为 null，不抛异常
user?.Tasks?.Count ?? 0 // null 时默认返回 0
```

## 🔄 枚举

```csharp
enum Role { Admin, User, Guest }

Role r = Role.Admin;
```

## 🧱 类继承与接口

```csharp
public class Animal {
    public virtual void Speak() { Console.WriteLine("Sound"); }
}

public class Dog : Animal {
    public override void Speak() { Console.WriteLine("Bark"); }
}

public interface IMove {
    void Move();
}

public class Car : IMove {
    public void Move() { Console.WriteLine("Drive"); }
}
```

## 🧬 LINQ 基本操作

```csharp
var names = users
    .Where(u => u.Age > 18)
    .Select(u => u.Name)
    .ToList();
```

## 🔄 Switch 表达式（C# 8+）

```csharp
string msg = role switch {
    Role.Admin => "管理员",
    Role.User => "普通用户",
    _ => "访客"
};
```

---

🔚 **提示：**

* 所有类必须写在命名空间中（但 .NET 6 起可以省略 `namespace` 和 `Main`）。
* `Console.WriteLine()` 是打印输出，调试很好用。
* 方法、类的访问控制用 `public`, `private`, `protected`。

---