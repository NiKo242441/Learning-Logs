# 🧩 Git 常见操作命令与步骤手册（适用于团队协作）

## 🔧 初始配置（只需一次）

```bash
git config --global user.name "你的名字"
git config --global user.email "你的邮箱"
```

---

## 📅 克隆远程仓库

```bash
git clone 仓库地址
cd 项目名
```

### 查看当前仓库
```
git remote -v
```

### 切换远程仓库
```
git remote set-url origin https://gitee.com/你的用户名/你的仓库名.git
```

例如：

```bash
git clone https://team-git.icode8.net/DayDayUp/Team-Knowledge.git
cd Team-Knowledge
```

---

## 🌱 创建并切换到自己的 feature 分支

```bash
git checkout -b feature/你的名字-模块名
```

示例：

```bash
git checkout -b feature/niko
```

---

## 📝 添加文件或修改代码后提交

```bash
git add .                     # 添加全部改动
git add "文档名称"             # 添加某个文档
git commit -m "feat: 添加某功能或文档"
```

---

## 🚀 推送当前分支到远程仓库

```bash
git push origin feature/niko
```

---

## 🌐 设置分支与远程跟踪（首次推送后建议设置）

```bash
git push --set-upstream origin feature/你的名字-模块名
```

---

## 🔄 从主干分支同步更新（避免冲突）

```bash
git checkout develop          # 先切换到主干分支
git pull origin develop       # 拉取远程更新
git checkout feature/你的分支
git merge develop             # 合并主干到你的分支
```

---

## 🧹 删除远程分支（如：改名后不再需要旧分支）

```bash
git push origin --delete 旧分支名
```
---
## 🧹 删除远程分支文件夹
```
git rm -r folderName
```
---

## 🔀 重命名本地分支

```bash
git branch -m 新分支名
```

---

## 🗐 查看当前分支和提交记录

```bash
git branch            # 查看本地分支
git branch -r         # 查看远程分支
git log --oneline     # 看提交历史（简洁版）
```

---

## 远程仓库设置
```
git remote set-url origin https://team-git.icode8.net/DayDayUp/Team-Knowledge.git
```

## 📥 拉取远程其他分支

```bash
git checkout -b 本地分支名 origin/远程分支名
```

---

## 😀 修改后重新提交（如忘记 add 文件）

```bash
git add .
git commit --amend
```

---

## ✅ 合并请求（Merge Request）

1. 推送 feature 分支到远程
2. 登录应用平台（如 Gitee 或私有 GitLab）
3. 进入项目页面 → 找到你的分支 → 点击 “发起合并请求”
4. 填写描述，选择目标分支（如 develop）
5. 提交等待审核

---

## 🧠 分支命名建议规范（GitFlow）

| 分支类型 | 命名格式              | 用途说明      |
| ---- | ----------------- | --------- |
| 主分支  | `main` / `master` | 稳定版本/上线版本 |
| 开发分支 | `develop`         | 日常开发主线    |
| 功能分支 | `feature/模块名`     | 开发新功能     |
| 修复分支 | `hotfix/问题描述`     | 线上紧急修复    |
| 发布分支 | `release/v1.0`    | 发布前预处理版本  |

————————————————————————————————————————————————————————————————————————————

# Git 添加和提交文档的标准流程

在 VSCode 里操作，项目文件夹已打开。

---

## 1. 新建或修改文档

- 在 VSCode 左侧资源管理器里，**新建一个 `.md` 文件** 或 **打开已有的 `.md` 文件并编辑内容**。
- 编辑完成后，**保存文件**（快捷键 `Ctrl + S`）。

---

## 2. 打开终端（确保当前目录是项目根目录）

- 在 VSCode 中按 ``Ctrl + ` `` 打开终端。
- 终端默认路径就是你的项目目录，如果不是，手动切换：

```bash
cd 路径/到/你的项目
```
---

## 3. 将文件添加到暂存区

- 添加单个文件

```bash
git add 文件名.md
```

- 一次添加所有改动
```bash
git add .
```

## 4. 提交更改

```bash
git commit -m "简短描述本次修改内容"
```

- 一次添加所有改动
```bash
git add .
```

--- 

## 5. 推送到远程仓库

```bash
git push
```

## 提交类型一览
feat: ✨ 添加了新功能  
fix: 🐛 修复了一个 bug  
docs: 📝 只改动了文档  
style: 💅 改了格式/缩进/空格等  
refactor: ♻️ 重构了代码  
test: ✅ 添加或修改测试  
chore: 🔧 修改了构建/配置项

## 示例
feat(login): 添加登录表单与后端接口对接  
fix(user): 修复用户列表页数据展示错误  
docs: 更新 README 添加使用说明

---

## 团队仓库
https://team-git.icode8.net/DayDayUp/Team-Knowledge

---

- time:2025/7/18





