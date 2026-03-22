# Git 操作指南与常见问题解决

## 一、Git 仓库初始化与项目上传

### 1. 本地仓库初始化
```bash
# 进入项目目录
cd /path/to/your/project

# 初始化 Git 仓库
git init

# 创建 .gitignore 文件
touch .gitignore
```

### 2. 常用 .gitignore 配置
```
# 依赖相关
node_modules/
vendor/

# 构建输出
dist/
build/
out/

# 环境配置和敏感信息
.env
.env.local
.env.*.local

# 系统文件
.DS_Store               # Mac
Thumbs.db               # Windows

# 编辑器配置
.vscode/
.idea/
*.sublime-*
*.swp
*.swo

# 日志和缓存
logs/
cache/
*.log

# 测试相关
coverage/
```

### 3. 首次提交代码
```bash
# 添加文件到暂存区
git add .

# 提交到本地仓库
git commit -m "Initial commit: 项目初始化"
```

### 4. 关联远程仓库并推送
```bash
# 关联远程仓库
git remote add origin [远程仓库地址]

# 推送本地代码（master分支推送到main分支）
git push -u origin master:main
```


## 二、分支管理

### 1. 分支基本操作
```bash
# 查看所有分支
git branch

# 创建新分支
git checkout -b feature/功能名称
# 或
git switch -c feature/功能名称

# 切换到指定分支
git checkout 分支名
# 或
git switch 分支名

# 删除本地分支
git branch -d 分支名

# 删除远程分支
git push origin --delete 分支名
```

### 2. 合并分支流程
```bash
# 1. 切换到目标分支（如main）并拉取最新代码
git checkout main
git pull origin main

# 2. 合并开发分支
git merge feature/功能分支

# 3. 解决冲突（如有）并提交
git add .
git commit -m "合并 feature/功能分支，解决冲突"

# 4. 推送合并结果
git push origin main
```


## 三、常见错误与解决方法

### 1. 推送失败：failed to push some refs
```bash
# 原因：本地与远程分支不一致
# 解决：先拉取远程更新并合并
git pull origin main --allow-unrelated-histories
git push -u origin main
```

### 2. 合并不相关历史：fatal: refusing to merge unrelated histories
```bash
# 允许合并不相关历史
git merge origin/main --allow-unrelated-histories
```

### 3. 网络连接问题
```bash
# 连接超时或被重置
# 解决1：检查网络或切换网络

# 解决2：清除代理设置
git config --global --unset http.proxy
git config --global --unset https.proxy

# 解决3：改用SSH协议
git remote remove origin
git remote add origin git@github.com:用户名/仓库名.git
```


## 四、协作相关

### 1. 权限控制
- 个人私有仓库：默认只有所有者可直接提交到main分支
- 公开仓库：其他人需通过Fork + PR方式贡献代码
- 可通过仓库设置添加协作者并分配权限

### 2. 分支保护
- 在GitHub仓库设置中可配置main分支保护规则
- 推荐开启：要求代码审核才能合并到main分支

### 3. Pull Request (PR) 流程
1. 推送个人分支到远程：`git push -u origin 个人分支名`
2. 在GitHub网页创建PR，选择目标分支
3. 等待审核通过后合并
4. 合并后可删除远程个人分支


## 五、查看历史记录

### 1. 查看提交历史
```bash
# 基本查看
git log

# 简洁查看
git log --oneline

# 查看分支合并历史
git log --graph --oneline
```

### 2. 查看PR历史
- 通过GitHub网页：仓库 → Pull requests → 选择特定PR
- 即使源分支被删除，PR页面仍保留所有记录：提交、评论、审核等
- 查看已删除分支记录：`git reflog`


## 六、日常开发流程
```bash
# 1. 确保本地main分支最新
git checkout main
git pull

# 2. 创建新分支开发
git checkout -b feature/新功能

# 3. 开发过程中定期提交
git add .
git commit -m "描述修改内容"

# 4. 推送个人分支到远程
git push -u origin feature/新功能

# 5. 完成后创建PR或合并到main
```


2026-3-23
### 上班代码拉取提交基本流程

1. 拉主分支最新代码
git pull origin feature/v0.0.2

2. 查看修改内容
git status
git diff 文件名

3. 只添加需要提交的文件
git add src/tabbar/config.ts
git add src/tabbar/index.vue
git add src/pages/order/
git add src/static/images/order/

4. 提交（规范格式）
git commit -m "feat: 新增订单页面"


5. 推送到自己分支
git push origin feature/v0.0.2-wgt
* 第一次推送到远程的仓库必须要加 -u
```git
git push -u origin feature/v0.0.2-wgt
```
---


# 🚀 开发者标准流程
## 1. 开发前：拉取主分支最新代码
```bash
# 切换到主分支
git checkout feature/v0.0.2

# 拉最新代码
git pull origin feature/v0.0.2

# 切回自己的分支
git checkout feature/v0.0.2-wgt

# 把主分支代码合并到自己分支（避免冲突）
git merge feature/v0.0.2
```

## 2. 开发完：查看修改
```bash
# 查看修改了哪些文件
git status

# 查看具体改动（可选）
git diff
```

## 3. 添加要提交的文件
```bash
git add src/tabbar/config.ts
git add src/tabbar/index.vue
git add src/pages/order/
git add src/static/images/order/
```

## 4. 规范提交
```bash
git commit -m "feat: 新增订单页面、tabbar配置、订单图标"
```

## 5. 推送到自己的分支
```bash
# 第一次推送（必须加 -u）
git push -u origin feature/v0.0.2-wgt

# 以后再次推送，直接用
git push
```

## 6. 提 PR（组长就能看到了）
```bash
gh pr create --base feature/v0.0.2 --head feature/v0.0.1-chuqing --title "feat: 新增" --body "新增github.md"
```

---

# ✅ 你的任务到此 **全部完成**
剩下的：
- 审核 PR
- 合并代码
- 部署更新

都是 **组长/管理员** 做的，你不用管！

---

# 🔥 **组长专用 Git 流程（完整、简洁、公司标准）**
你是**组长 / 仓库管理员**，只负责**审核、合并、管理代码**，不用写业务代码。

我给你整理**最干净、最实用**的组长流程👇

---

# ✅ 一、组长日常工作（核心）
1. 看组员提交的 **PR**
2. **审核代码**（有没有问题）
3. **通过/驳回**
4. **合并到主分支**
5. 保持主分支稳定

---

# ✅ 二、组长完整命令行流程

## 1. 拉取最新主分支代码（随时保持最新）
```bash
git checkout feature/v0.0.2
git pull origin feature/v0.0.2
```

---

## 2. 查看所有待审核的 PR（命令行）
```bash
gh pr list
```
会显示：
- 谁提的
- 改了什么
- 能不能合并

---

## 3. 查看某个 PR 的代码改动（审核）
```bash
gh pr checkout 12
# 12 是 PR 编号
```

```bash
gh pr diff 12
```

---

## 4. 审核 PR（通过 / 驳回）
### ✅ 通过（同意合并）
```bash
gh pr review 12 --approve
```

### ❌ 驳回（要求修改）
```bash
gh pr review 12 --request-changes --body "代码有问题，请修改XXX"
```

---

## 5. 审核通过 → 合并到主分支
```bash
gh pr merge 12 --squash
```
--squash：让主分支历史干净整洁

---

## 6. 合并后，本地同步最新代码
```bash
git checkout feature/v0.0.2
git pull
```

---

## 7. （可选）合并后删除组员旧分支
```bash
gh pr edit 12 --delete-branch
```

---

# ✅ 三、组长网页端操作（更简单）
1. 打开 GitHub → Pull requests
2. 点进组员的 PR
3. 点 **Files changed** 看代码
4. 点 **Review changes → Approve**
5. 点 **Merge pull request**
6. 完成

---

# ✅ 四、组长最重要的 3 条命令
```bash
gh pr list       # 查看所有PR
gh pr review --approve  # 审核通过
gh pr merge --squash    # 合并代码
```

---

# 🎯 一句话总结组长工作
**查看 PR → 审核代码 → 批准 → 合并 → 保持主分支稳定**

---

需要我把**【组员流程 + 组长流程】合成一份完整团队文档**吗？
你直接发给团队用就行！