---
name: github-push
description: GitHub 代码提交发布工具。自动引导：检测仓库类型（新建/现有）、确认版本号（自动递增 patch）、commit + tag + push。触发词：提交代码、推送代码、发布到GitHub、上传代码、同步到GitHub、/push
---

# GitHub 代码提交与发布技能

## 激活条件

**显式调用：** `/push`、`/commit-push`

**意图识别（自动触发）：**
- "提交代码"
- "推送代码"
- "发布到 GitHub"
- "上传代码"
- "同步到 GitHub"
- "提交并推送"
- "把代码提交上去"

---

## 自主执行规则

**无需确认直接执行（只读 / 状态检查）：**
- `gh auth status` — 检查登录状态
- `git status` — 查看变更
- `git remote -v` — 查看远程仓库
- `git describe --tags` — 获取最新版本号
- `git log --oneline -5` — 查看最近提交
- `git rev-parse --is-inside-work-tree` — 检测是否 git 仓库

**执行前必须询问用户确认：**
- `gh repo create` — 在 GitHub 创建新仓库
- `git init` — 初始化本地仓库
- `git add` / `git commit` — 暂存并提交
- `git tag` — 打版本标签
- `git push` — 推送到远程

---

## 完整工作流

### 第一步：前置检查（自动执行）

```bash
# 检查 gh CLI 是否已登录
gh auth status 2>&1
```

若未登录，立即停止并提示：
> ⚠️ 未登录 GitHub，请先运行：`gh auth login`
> 完成后再次说"提交代码"

若已登录，继续执行。

### 第二步：检测当前目录状态（自动执行）

```bash
# 是否是 git 仓库
git rev-parse --is-inside-work-tree 2>/dev/null

# 是否有远程仓库
git remote get-url origin 2>/dev/null

# 显示当前变更
git status --short
```

### 第三步：询问用户——仓库类型

根据检测结果向用户展示并确认：

**情况 A：已有远程仓库**
```
检测到远程仓库：https://github.com/xxx/yyy
选择：
  1. ✅ 使用这个仓库（推送到 origin）
  2. 🆕 新建仓库并替换
```

**情况 B：本地 git 仓库但无远程**
```
当前目录是 git 仓库，但还没有 GitHub 远程仓库。
新建 GitHub 仓库：
  - 仓库名称：[当前目录名]（可修改）
  - 可见性：public / private
```

**情况 C：非 git 仓库**
```
当前目录不是 git 仓库，需要先初始化。
将执行：git init
然后在 GitHub 新建仓库：
  - 仓库名称：[当前目录名]（可修改）
  - 可见性：public / private
```

### 第四步：询问用户——版本号

```bash
# 获取最新 tag
LATEST=$(git describe --tags --abbrev=0 2>/dev/null || echo "v0.0.0")

# 自动递增 patch 位
# v1.2.3 → v1.2.4
# v0.0.0 → v0.0.1
MAJOR=$(echo $LATEST | cut -d. -f1 | tr -d 'v')
MINOR=$(echo $LATEST | cut -d. -f2)
PATCH=$(echo $LATEST | cut -d. -f3)
NEXT="v${MAJOR}.${MINOR}.$((PATCH + 1))"
```

向用户展示：
```
当前版本：v1.2.3
建议版本：v1.2.4（patch +1）

确认用 v1.2.4，还是输入自定义版本？
```

### 第五步：执行提交与推送（用户确认后）

**现有仓库流程：**
```bash
git add -A
git commit -m "release: v{VERSION}"
git tag "v{VERSION}"
git push origin HEAD --tags
```

**新建仓库流程：**
```bash
# 若需要 git init
git init
git add -A
git commit -m "release: v{VERSION}"

# 创建 GitHub 仓库并关联
gh repo create {NAME} --{public|private} --source=. --remote=origin --push

# 打 tag 并推送
git tag "v{VERSION}"
git push --tags
```

### 第六步：完成输出

```bash
# 获取仓库 URL
gh repo view --json url --jq '.url'
```

输出示例：
```
✅ 已发布 v1.2.4
📦 仓库：https://github.com/username/repo-name
🏷️  标签：v1.2.4
```

---

## 错误处理

| 错误 | 原因 | 处理 |
|------|------|------|
| `not logged into any GitHub hosts` | gh 未登录 | 提示运行 `gh auth login` |
| `nothing to commit` | 没有变更 | 提示当前无变更，询问是否只打 tag |
| `rejected (non-fast-forward)` | 远程有新提交 | 建议先 `git pull --rebase` |
| `Repository not found` | 仓库不存在或无权限 | 检查 gh auth 和仓库名 |
| `tag already exists` | 版本号重复 | 提示选择不同版本号 |

---

## 输出风格

- 使用中文交互
- 每步操作前展示将要执行的命令
- 用 ✅ / ⚠️ / ❌ 标记状态
- 完成后提供可点击的仓库链接
