# Git 使用指南

## 目录
1. [基础概念](#基础概念)
2. [初始配置](#初始配置)
3. [基本命令](#基本命令)
4. [分支管理](#分支管理)
5. [远程操作](#远程操作)
6. [撤销与回滚](#撤销与回滚)
7. [高级技巧](#高级技巧)
8. [常见问题](#常见问题)

## 基础概念

### Git 工作流程
Git 包含三个主要区域：
- **工作区 (Working Directory)**: 你的本地文件系统
- **暂存区 (Staging Area)**: 准备提交的文件
- **本地仓库 (Local Repository)**: 提交的历史记录
- **远程仓库 (Remote Repository)**: GitHub/GitLab等服务器上的仓库

### 文件状态
- **未跟踪 (Untracked)**: 新文件，未被Git管理
- **已修改 (Modified)**: 文件已修改但未暂存
- **已暂存 (Staged)**: 文件已暂存，等待提交
- **已提交 (Committed)**: 文件已保存到本地仓库

## 初始配置

### 全局配置
```bash
# 设置用户名
git config --global user.name "Your Name"

# 设置邮箱
git config --global user.email "your.email@example.com"

# 设置默认编辑器
git config --global core.editor "vim"

# 查看所有全局配置
git config --global --list
```

### 本地仓库配置
```bash
# 在仓库目录内设置本地配置
git config user.name "Local Name"
git config user.email "local.email@example.com"
```

## 基本命令

### 初始化和克隆
```bash
# 初始化新的本地仓库
git init

# 克隆远程仓库
git clone <repository-url>

# 克隆到指定目录
git clone <repository-url> <directory-name>

# 克隆指定分支
git clone -b <branch-name> <repository-url>
```

### 查看状态
```bash
# 查看工作区状态
git status

# 简洁输出
git status -s

# 查看修改详情
git diff

# 查看暂存区修改
git diff --staged

# 查看提交历史
git log

# 单行显示日志
git log --oneline

# 显示最近5条记录
git log -5

# 图形化显示分支历史
git log --graph --oneline --all
```

### 添加和提交
```bash
# 添加指定文件到暂存区
git add <file-name>

# 添加所有修改文件
git add .

# 交互式添加
git add -p

# 提交暂存区文件
git commit -m "Commit message"

# 修改上一条提交
git commit --amend

# 提交前检查
git commit -m "Message" --dry-run
```

### 推送和拉取
```bash
# 推送到远程仓库
git push origin <branch-name>

# 推送所有分支
git push origin --all

# 推送并设置上游分支
git push -u origin <branch-name>

# 拉取远程更新
git pull origin <branch-name>

# 拉取并自动变基
git pull --rebase origin <branch-name>

# 只获取不合并
git fetch origin
```

## 分支管理

### 创建和切换
```bash
# 查看本地分支
git branch

# 查看所有分支（包括远程）
git branch -a

# 创建新分支
git branch <branch-name>

# 创建并切换到新分支
git checkout -b <branch-name>

# 使用switch命令（较新的方式）
git switch -c <branch-name>

# 切换到已有分支
git checkout <branch-name>

# 切换到上一个分支
git checkout -
```

### 删除和重命名
```bash
# 删除本地分支
git branch -d <branch-name>

# 强制删除本地分支
git branch -D <branch-name>

# 删除远程分支
git push origin --delete <branch-name>

# 重命名分支
git branch -m <old-name> <new-name>

# 重命名当前分支
git branch -m <new-name>
```

### 合并分支
```bash
# 合并指定分支到当前分支
git merge <branch-name>

# 快速合并（如果可能）
git merge --ff-only <branch-name>

# 创建合并提交（禁用快速合并）
git merge --no-ff <branch-name>

# 衍合分支
git rebase <branch-name>

# 中止合并
git merge --abort

# 中止变基
git rebase --abort
```

## 远程操作

### 远程仓库管理
```bash
# 查看远程仓库
git remote

# 查看远程仓库详细信息
git remote -v

# 添加远程仓库
git remote add <name> <url>

# 移除远程仓库
git remote remove <name>

# 重命名远程仓库
git remote rename <old-name> <new-name>

# 查看远程仓库详情
git remote show <name>
```

### 推送和拉取
```bash
# 推送指定分支
git push origin <branch-name>

# 推送所有标签
git push origin --tags

# 拉取所有远程更新
git pull

# 更新远程分支引用
git fetch --all

# 设置追踪分支
git branch -u origin/<branch-name>
```

## 撤销与回滚

### 撤销修改
```bash
# 撤销工作区修改（未暂存）
git checkout -- <file-name>

# 使用restore命令（推荐）
git restore <file-name>

# 撤销暂存区修改
git reset HEAD <file-name>

# 使用restore命令
git restore --staged <file-name>

# 撤销所有未暂存修改
git checkout -- .
```

### 回滚提交
```bash
# 查看提交哈希
git log --oneline

# 回滚到指定提交（保留修改）
git reset --soft <commit-hash>

# 回滚到指定提交（丢弃工作区修改）
git reset --hard <commit-hash>

# 创建新提交来撤销更改
git revert <commit-hash>

# 回到上一个提交
git reset --hard HEAD^

# 回到上N个提交
git reset --hard HEAD~N
```

### Stash 临时保存
```bash
# 保存当前修改
git stash

# 带消息保存
git stash save "message"

# 查看保存列表
git stash list

# 应用最近的保存
git stash pop

# 应用指定的保存
git stash apply stash@{n}

# 删除指定保存
git stash drop stash@{n}

# 清空所有保存
git stash clear
```

## 高级技巧

### 标签管理
```bash
# 查看标签列表
git tag

# 创建轻量标签
git tag <tag-name>

# 创建注解标签
git tag -a <tag-name> -m "message"

# 查看标签详情
git show <tag-name>

# 删除本地标签
git tag -d <tag-name>

# 删除远程标签
git push origin --delete <tag-name>

# 推送标签
git push origin <tag-name>

# 推送所有标签
git push origin --tags
```

### 搜索和查找
```bash
# 搜索提交信息
git log --grep="pattern"

# 搜索代码变化
git log -S "code-string"

# 查找修改文件的提交
git log -- <file-name>

# 查看文件历史
git log -p <file-name>

# 查看谁修改了某一行
git blame <file-name>

# 查找包含特定提交的分支
git branch --contains <commit-hash>
```

### Cherry-pick
```bash
# 应用指定提交到当前分支
git cherry-pick <commit-hash>

# 应用多个提交
git cherry-pick <commit-hash1> <commit-hash2>

# 应用提交范围
git cherry-pick <start-commit>..<end-commit>

# 中止cherry-pick
git cherry-pick --abort
```

### 其他高级命令
```bash
# 交互式变基（整理提交历史）
git rebase -i HEAD~3

# 查看引用日志
git reflog

# 查看某个对象的详细信息
git cat-file -p <object-hash>

# 统计代码行数
git diff --stat HEAD~1

# 清理未跟踪文件
git clean -fd
```

## 常见问题

### Q1: 如何撤销已推送的提交？
```bash
# 方法1：使用revert创建新提交
git revert <commit-hash>
git push origin <branch-name>

# 方法2：使用reset并强制推送（谨慎使用）
git reset --hard <commit-hash>
git push origin <branch-name> --force
```

### Q2: 如何修改已提交的提交信息？
```bash
# 修改最后一条提交
git commit --amend -m "new message"

# 修改历史提交（使用交互式变基）
git rebase -i HEAD~n
# 然后将要修改的提交改为 'reword'
```

### Q3: 如何合并两个本地仓库？
```bash
# 在目标仓库中添加源仓库
git remote add source <source-repository-url>
git fetch source

# 合并source分支
git merge source/main

# 删除远程引用
git remote remove source
```

### Q4: 如何处理merge冲突？
```bash
# 查看冲突文件
git status

# 手动编辑冲突文件，然后：
git add <resolved-file>

# 完成合并
git commit -m "Merge resolved"

# 或中止合并
git merge --abort
```

### Q5: 如何同步fork的仓库？
```bash
# 添加上游仓库
git remote add upstream <original-repository-url>

# 拉取上游更新
git fetch upstream

# 变基到最新的上游main
git rebase upstream/main

# 推送到你的fork
git push origin main -f
```

### Q6: 如何只克隆特定分支？
```bash
# 克隆单个分支
git clone -b <branch-name> --single-branch <repository-url>

# 克隆特定深度（加快速度）
git clone --depth 1 <repository-url>
```

## 最佳实践

1. **提交前检查**: 使用`git diff`查看修改内容
2. **清晰的提交信息**: 写有意义的提交说明
3. **定期拉取**: 避免分支偏离太远
4. **使用分支**: 为新功能创建独立分支
5. **保护主分支**: 配置分支保护规则
6. **代码审查**: 使用Pull Request进行代码审查
7. **及时删除**: 删除已合并的分支
8. **备份重要提交**: 使用标签标记重要版本

---

**创建时间**: 2026-01-20
**版本**: 1.0
