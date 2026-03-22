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