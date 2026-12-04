# **Git 与版本控制 - DevOps 面试题（150 题）**

欢迎阅读 **Git 与版本控制** 完整题库，包含 **150 道全面的面试题及详细答案**，涵盖 Git 内部机制（对象数据库、Blob、Tree、Commit）、高级分支与合并、交互式变基、拣选、二分查找、子模块、通过 Reflog 灾难恢复以及 GitOps 工作流。

---

## 🟢 **第一部分：Git 内部机制与核心原理（第 1–50 题）**

### **1. 什么是 Git？其有向无环图（DAG）架构如何工作？**
**答案：** Git 是分布式版本控制系统，将项目历史存储为经过密码学哈希的对象组成的不可变有向无环图（DAG）。不同于基于增量的版本控制系统（SVN），Git 在每次提交时对整个项目目录树创建快照，并通过 SHA1/SHA256 哈希将子提交链接回父提交。

### **2. 解释 `.git/objects/` 中的四种核心 Git 对象类型。**
**答案：**
1. **Blob：** 存储纯粹的未压缩文件内容（数据载荷），不包含文件名、目录结构或权限。
2. **Tree：** 表示目录；将文件名、文件权限（`100644`、`100755`）和目录结构映射到相应 Blob 与子 Tree 的 SHA 哈希。
3. **Commit：** 包含指向根 Tree 对象的指针、父提交 SHA、带时间戳的作者/提交者元数据以及提交消息。
4. **附注标签：** 指向提交 SHA 的独立对象，带有打标签者元数据、时间戳、GPG 签名和标签消息。

### **3. 解释 Git 的三棵树（三个区域）。**
**答案：**
1. **工作目录：** 物理磁盘上用于实际编辑代码的本地沙箱文件。
2. **暂存区（索引）：** 二进制文件（`.git/index`），缓存为下次提交准备的精确快照。
3. **仓库（`HEAD`）：** `.git/` 中包含全部已提交历史的不可变对象数据库。

### **4. `git add` 底层如何工作？**
**答案：**
1. 使用 zlib 压缩文件内容，在 `.git/objects/` 中创建以 SHA1/SHA256 哈希命名的 **Blob 对象**。
2. 更新**索引文件**（`.git/index`），将文件路径映射到新创建的 Blob SHA。

### **5. `git commit` 底层如何工作？**
**答案：**
1. 写入表示索引中所记录目录的 **Tree 对象**。
2. 创建 **Commit 对象**，指向顶层根 Tree，并包含父提交 SHA、作者元数据和消息。
3. 将当前分支引用指针（`.git/refs/heads/<branch>`）向前移动，指向新的 Commit SHA。

### **6. 什么是 Git 中的 `HEAD`？什么是“分离 HEAD”？**
**答案：**
- **`HEAD`：** 符号引用指针（`.git/HEAD`），指向当前检出的分支引用（例如 `ref: refs/heads/main`）。
- **分离 `HEAD`：** `HEAD` 直接指向特定 **Commit SHA**，而非命名分支引用。分离 HEAD 状态下创建的新提交会成为孤立提交，除非创建新分支，否则将被垃圾回收清除。

### **7. 比较 `git merge` 与 `git rebase`。**
**答案：**
- **`git merge`：** 创建非破坏性的三方合并提交，结合两个分支的历史。保留真实历史背景和时间顺序时间戳。
- **`git rebase`：** 将当前分支的提交在目标基分支顶部重放，重写提交 SHA，生成干净的线性提交历史。

### **8. 快进合并与三方合并（`--no-ff`）有什么区别？**
**答案：**
- **快进合并：** 如果目标分支从分叉以来没有新提交，Git 只向前移动分支指针，不创建新的合并提交。
- **三方合并（`--no-ff`）：** 显式创建包含两个父提交的合并提交，保留可视化分支拓扑。

### **9. 什么是 `git cherry-pick`？它如何工作？**
**答案：** 将其他分支某个特定提交引入的精确差异应用到当前分支，创建带有新 SHA 和时间戳的全新提交。

### **10. `git revert` 与 `git reset` 有什么区别？**
**答案：**
- **`git revert <commit>`（对公共分支安全）：** 创建一个向前推进的*新*提交，应用目标提交的精确反向差异，保留 Git 历史。
- **`git reset`（对共享分支危险）：** 向后移动分支指针，重写历史。

### **11. 解释 `git reset --soft`、`--mixed` 与 `--hard`。**
**答案：**
- **`--soft`：** 向后移动分支 `HEAD`；保持暂存区（索引）和工作目录不变（变更仍已暂存）。
- **`--mixed`（默认）：** 向后移动 `HEAD`，取消索引中的暂存变更；工作目录文件不变。
- **`--hard`（破坏性）：** 向后移动 `HEAD`，彻底清除索引和工作目录中的全部变更，丢弃未提交的工作。

### **12. 什么是 `git reflog`？如何用于灾难恢复？**
**答案：** 本地按时间排序的台账，记录本地仓库中 `HEAD` 的每一次移动（提交、检出、变基、硬重置）。
- **恢复：** 如果工程师误执行 `git reset --hard HEAD~5`，运行 `git reflog` 可找到重置前的提交 SHA。运行 `git reset --hard HEAD@{1}` 可在 1 秒内恢复全部丢失提交。

### **13. 什么是 `git stash`？`stash pop` 与 `stash apply` 有何区别？**
**答案：** 将未提交变更（脏工作树）临时搁置到内部栈（`stash@{0}`）：
- **`git stash pop`：** 应用贮藏的变更，并从贮藏栈移除该条目。
- **`git stash apply`：** 应用贮藏的变更，但保留贮藏栈中的条目。

### **14. 什么是 `git bisect`？如何自动化调试？**
**答案：** 使用二分查找算法，在已知正常提交和已知异常提交之间找到引入回归缺陷的精确提交：
```bash
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
# Git 检出中间提交；测试后标记为 'git bisect good' 或 'bad'
```

### **15. 什么是 `git clean`？**
**答案：** 删除工作目录中的未跟踪文件（`git clean -fd` 删除未跟踪文件和目录）。

### **16. 什么是 `.gitignore`？为什么无法忽略已跟踪文件？**
**答案：** `.gitignore` 指定 Git 应忽略的未跟踪文件。如果文件在加入 `.gitignore` 前已提交到 Git 历史，Git 会继续跟踪。要忽略它，需先取消跟踪：`git rm --cached <file>`。

### **17. `git submodule` 与 `git subtree` 有什么区别？**
**答案：**
- **`submodule`：** 作为独立嵌套仓库，指向特定外部 Git 仓库的提交 SHA。
- **`subtree`：** 将外部仓库源码作为普通文件直接嵌入父仓库树。

### **18. 什么是 `git commit --amend`？**
**答案：** 将暂存变更与最近一次提交结合，重写其提交消息、Tree 和 SHA。*仅用于尚未推送的本地提交。*

### **19. `git pull` 与 `git fetch` 有什么区别？**
**答案：**
- **`git fetch`：** 将远程提交、分支和标签下载到本地 `.git` 仓库，不修改工作文件。
- **`git pull`：** 执行 `git fetch` 后立即执行 `git merge FETCH_HEAD`（若已配置，则执行 `git rebase`）。

### **20. 什么是 `git blame`？**
**答案：** 为文件每一行标注最后修改该行的提交哈希、作者姓名和时间戳。

### **21. 什么是 `git log --graph --oneline --decorate --all`？**
**答案：** 以紧凑、易读的 ASCII 图展示分支拓扑、合并点、标签和提交。

### **22. `git diff` 与 `git diff --staged` 有什么区别？**
**答案：**
- **`git diff`：** 显示工作目录与暂存区之间的变更（未暂存变更）。
- **`git diff --staged`（或 `--cached`）：** 显示暂存区与上次提交（`HEAD`）之间的变更。

### **23. 什么是 Git 底层命令与上层命令？**
**答案：**
- **上层命令（面向用户）：** 日常开发使用的高级命令（`git add`、`git commit`、`git merge`、`git checkout`）。
- **底层命令（底层核心）：** 操作原始对象数据库的低级命令（`git hash-object`、`git cat-file`、`git write-tree`、`git commit-tree`）。

### **24. 什么是 `git cat-file`？**
**答案：** 检查 `.git/objects/` 中原始 Git 对象的底层命令：
- `git cat-file -t <sha>`：显示对象类型（`blob`、`tree`、`commit`、`tag`）。
- `git cat-file -p <sha>`：以易读格式输出解压后的对象内容。

### **25. 什么是 `git hash-object`？**
**答案：** 计算文件载荷的 SHA1/SHA256 哈希，并可选择将其作为 zlib 压缩的 blob 写入 `.git/objects/`（`git hash-object -w file.txt`）。

### **26. 什么是 Git 引用（`ref`）？**
**答案：** 位于 `.git/refs/` 下的简单文本文件，包含 40 字符的 Commit SHA（例如 `.git/refs/heads/main` 指向 `main` 的顶端提交）。

### **27. 什么是符号引用（`symref`）？**
**答案：** 指向另一个引用文件而非原始 Commit SHA 的引用文件（例如 `.git/HEAD` 包含 `ref: refs/heads/main`）。

### **28. 什么是远程跟踪分支（`refs/remotes/origin/main`）？**
**答案：** 本地只读书签，记录上一次 `git fetch` 操作时远程服务器上的分支状态。

### **29. 什么是 `.git/config` 层级？**
**答案：** 配置按优先级递增的三个层级求值：
1. **系统级（`/etc/gitconfig`）：** 适用于所有操作系统用户。
2. **全局级（`~/.gitconfig`）：** 适用于当前用户的全部仓库。
3. **本地级（`.git/config`）：** 严格限定在当前仓库。

### **30. 什么是 `git remote`？如何管理远程上游镜像？**
**答案：**
- `git remote add upstream <url>`：添加第二个远程仓库（用于开源 fork 工作流）。
- `git remote -v`：列出已配置的远程 URL。
- `git remote prune origin`：删除服务端已删除远程分支对应的过时本地引用。

### **31. 什么是 `git tag`（轻量标签与附注标签）？**
**答案：**
- **轻量标签：** 直接包含 Commit SHA 的简单指针文件（`git tag v1.0`）。
- **附注标签：** 完整 Git 对象，包含打标签者身份、时间戳、GPG 签名和消息（`git tag -a v1.0 -m "Release v1.0"`）。

### **32. `git checkout`、`git switch` 与 `git restore`（Git 2.23+）有什么区别？**
**答案：**
- `git checkout` 同时承担分支切换和文件恢复，职责过多。
- **`git switch <branch>`：** 专门用于切换分支的命令。
- **`git restore <file>`：** 专门用于丢弃工作目录或暂存文件修改的命令。

### **33. 什么是 `git shortlog`？**
**答案：** 按作者姓名分组汇总 `git log` 输出，显示提交数量和标题。

### **34. 什么是 `git show`？**
**答案：** 显示某个提交或标签的提交元数据、作者以及它引入的完整统一差异。

### **35. 什么是 `git status -s`（简短格式）？**
**答案：** 以紧凑的两列格式显示仓库状态（`M` 已修改、`A` 已添加、`??` 未跟踪）。

### **36. 什么是 `git archive`？**
**答案：** 将特定提交或标签的项目树导出为压缩 zip 或 tar 归档，不包含 `.git` 目录（`git archive -o release.zip HEAD`）。

### **37. 什么是 `git bundle`？**
**答案：** 将整个仓库分支和提交历史打包为单个可移植二进制文件，支持在物理隔离网络之间离线传输 Git 数据。

### **38. 什么是 `git update-ref`？**
**答案：** 无需移动 `HEAD`，即可安全更新或创建指向特定提交 SHA 的引用文件的底层命令。

### **39. 什么是 `git rev-parse`？**
**答案：** 将人类可读的分支名、标签或相对修订（`HEAD~3`、`main^2`）转换为规范的 40 字符 Commit SHA。

### **40. 什么是 `git merge-base`？**
**答案：** 查找两个分支的最佳共同祖先提交，Git 内部用其计算三方合并差异。

### **41. 什么是 `git describe`？**
**答案：** 查找某提交可达的最近附注标签，并附加额外提交数量和当前提交哈希（`v1.4.0-12-g2a1b3c`）。

### **42. `git rm` 与 `git rm --cached` 有什么区别？**
**答案：**
- `git rm <file>`：同时从暂存区和本地工作目录磁盘删除文件。
- `git rm --cached <file>`：从暂存区删除文件（在 Git 中停止跟踪），但保留本地磁盘上的文件。

### **43. 什么是 `git mv`？**
**答案：** 重命名或移动文件，自动在索引中以删除和添加暂存变更（提交时检测为重命名）。

### **44. 什么是 `git ls-files`？**
**答案：** 列出当前 Git 索引或工作目录中全部已跟踪文件的底层命令。

### **45. 什么是 `git ls-tree`？**
**答案：** 列出 Tree 对象内容（模式、类型、SHA、名称）的底层命令（`git ls-tree HEAD`）。

### **46. 什么是 `git write-tree`？**
**答案：** 从索引当前内容创建 Tree 对象，并写入 `.git/objects/` 的底层命令。

### **47. 什么是 `git commit-tree`？**
**答案：** 根据给定的 Tree SHA、父提交 SHA 和提交消息创建 Commit 对象的底层命令。

### **48. 什么是 `git pack-objects` 和包文件（`.pack` / `.idx`）？**
**答案：** Git 使用增量压缩算法，将分散的单个对象文件压缩为单个包文件，并生成索引文件（`.idx`）以支持快速二分查找。

### **49. 什么是 `git unpack-objects`？**
**答案：** 从打包的 `.pack` 归档文件中提取单个松散对象文件。

### **50. 什么是 `git count-objects`？**
**答案：** 统计 `.git/` 中松散和打包对象的数量，并报告仓库占用的总磁盘空间。

---

## 🟡 **第二部分：高级分支、变基与合并冲突处理（第 51–100 题）**

### **51. 如何执行交互式变基（`git rebase -i`）？**
**答案：**
```bash
git rebase -i HEAD~4
```
打开编辑器，提供以下选项：
- `pick`：原样使用提交。
- `reword`：修改提交消息。
- `edit`：暂停以修订文件。
- `squash`：将提交合入前一个提交，并合并消息。
- `fixup`：将提交合入前一个提交，并丢弃消息。
- `drop`：删除提交。

### **52. 如何解决复杂 Git 合并冲突？**
**答案：**
1. Git 在发生冲突时停止，用冲突标记（`<<<<<<< HEAD`、`=======`、`>>>>>>>`）标注文件。
2. 检查冲突块；手动编辑代码以整合所需逻辑。
3. 暂存已解决的文件：`git add <file>`。
4. 完成操作：`git merge --continue` 或 `git rebase --continue`。

### **53. 什么是 `git rerere`（复用已记录的解决方案）？**
**答案：** 自动记录你解决合并冲突的方式。未来发生完全相同的冲突时（变基或分支更新期间），Git 使用已记录方案自动解决。通过 `git config --global rerere.enabled true` 启用。

### **54. 主干开发与 GitFlow 有什么区别？**
**答案：**
- **主干开发：** 开发者每天多次将小规模、频繁的提交合并到单一共享分支（`main`），支持 CI/CD。
- **GitFlow：** 使用长期分支（`develop`、`feature`、`release`、`hotfix`、`master`）的重型模型，会延迟集成并导致合并地狱。

### **55. `git push --force-with-lease` 与 `--force` 有什么区别？**
**答案：**
- **`--force`：** 无条件覆盖远程分支，可能破坏队友在此期间推送的提交。
- **`--force-with-lease`：** 如果远程分支引用自上次获取后已改变，则拒绝推送，防止覆盖尚未获取的远程工作。

### **56. 什么是 `git gc`（垃圾回收）？**
**答案：** 将松散对象打包为压缩包文件（`.pack`）、移除孤立不可达对象，并清理旧 reflog 条目，从而优化仓库存储。

### **57. 什么是 `git fsck`？**
**答案：** 文件系统一致性检查，验证 Git 数据库中对象的密码学连接关系和完整性，识别悬空 blob 和提交。

### **58. 什么是 `git-filter-repo`（BFG Repo-Cleaner）？**
**答案：** 高性能工具，用于从所有分支和标签的完整 Git 提交历史中永久移除敏感文件（泄露密码、大型二进制文件）。

### **59. 什么是 Git 钩子（`pre-commit`、`commit-msg`、`pre-push`）？**
**答案：** 位于 `.git/hooks/` 中的脚本，在生命周期关键节点自动执行（例如 `pre-commit` 在创建提交前运行代码检查和密钥扫描器）。

### **60. 什么是 Git 签名提交（GPG / SSH）？**
**答案：** 使用密码学私钥为提交签名（`git commit -S -m "msg"`）。GitHub 显示“已验证”徽标，证明提交真实性和作者身份。

### **61. 什么是 `git rebase --onto`？**
**答案：** 将从旧功能分支分出的主题分支，迁移到完全不同的基分支：`git rebase --onto main old_feature client_branch`。

### **62. 什么是 `git cherry-pick -n`（不提交）？**
**答案：** 将目标提交的差异应用到工作目录和暂存区，但不创建提交，允许批量执行多次拣选。

### **63. 什么是 `git merge --squash`？**
**答案：** 将功能分支的全部提交合并成目标分支上的一组暂存变更，不创建合并提交，准备作为一次干净提交提交。

### **64. `git diff` 的三点（`...`）与两点（`..`）有什么区别？**
**答案：**
- `git diff branchA..branchB`：显示 branchA 和 branchB 顶端之间的直接差异。
- `git diff branchA...branchB`：显示 branchB 自其与 branchA 的共同合并基祖先以来引入的差异。

### **65. `git log` 的三点（`...`）与两点（`..`）有什么区别？**
**答案：**
- `git log master..feature`：显示 `feature` 中存在、但 `master` 中没有的提交。
- `git log master...feature`：显示任一分支中存在的提交，排除两者共有的提交（对称差集）。

### **66. 什么是 `git notes`？**
**答案：** 为已有提交附加任意元数据、代码审查评论或构建 URL，而不修改提交 SHA。

### **67. 什么是 `git worktree`？**
**答案：** 允许从单个已克隆仓库，在磁盘上不同目录中同时检出并开发多个分支。

### **68. 什么是 `git submodule update --init --recursive`？**
**答案：** 初始化、克隆并检出 `.gitmodules` 中声明的全部嵌套子模块。

### **69. 什么是 `git sparse-checkout`？**
**答案：** 配置工作目录，使其只填充大型单体仓库中的指定子目录，其余文件不在磁盘上实际生成。

### **70. 什么是 `git replace`？**
**答案：** 创建替换引用，允许嫁接历史仓库或改变提交历史视图，而不修改底层提交对象。

### **71. 什么是 `git shallow clone`（`--depth=N`）？**
**答案：** 只克隆最近 $N$ 个提交，形成截断历史，以优化流水线检出速度。

### **72. 什么是 `git blobless clone`（`--filter=blob:none`）？**
**答案：** 克隆全部提交树和历史，仅在检出文件时按需下载文件 blob，可在大型单体仓库中节省数 GB 空间。

### **73. 什么是 `git treeless clone`（`--filter=tree:0`）？**
**答案：** 只克隆提交对象，在检出时按需下载 tree 和 blob。

### **74. 什么是 `git commit --fixup` 与 `git rebase --autosquash`？**
**答案：**
- `git commit --fixup <sha>`：创建针对先前提交的修正提交。
- `git rebase -i --autosquash`：自动重新排序并标记所有修正提交，使其自动压缩合并到目标父提交。

### **75. 什么是 `git checkout -b <branch> --track <remote>/<branch>`？**
**答案：** 在单条命令中创建本地新分支并配置上游远程跟踪。

### **76. `git branch -D` 与 `-d` 有什么区别？**
**答案：**
- `-d`（安全）：仅当分支已完全合入上游时才删除。
- `-D`（强制）：无论合并状态如何都强制删除分支。

### **77. 什么是 `git remote prune origin`？**
**答案：** 清理 `refs/remotes/origin/` 下、远程 GitHub 服务器已删除的过时本地跟踪分支。

### **78. `git branch --merged` 与 `--no-merged` 有什么区别？**
**答案：**
- `--merged`：列出已合入 `HEAD` 的本地分支（可安全删除）。
- `--no-merged`：列出包含未合并提交的分支。

### **79. 什么是 `git push origin :<branch>`？**
**答案：** 删除服务器上远程分支的旧语法（等同于 `git push origin --delete <branch>`）。

### **80. 什么是 `git push origin --tags`？**
**答案：** 将全部本地标签推送到远程仓库。

### **81. 什么是 `git tag -d <tag>` 与 `git push origin :refs/tags/<tag>`？**
**答案：** 删除本地标签，并将其从远程仓库移除。

### **82. 什么是 `git config --global pull.rebase true`？**
**答案：** 配置 `git pull` 执行变基而非创建合并提交，以保持线性提交历史。

### **83. 什么是 `git config --global init.defaultBranch main`？**
**答案：** 将 `main` 设置为新初始化仓库的默认分支名。

### **84. 什么是 `git config --global core.autocrlf`？**
**答案：**
- `true`（Windows）：检出时将 LF 转为 CRLF，提交时将 CRLF 转为 LF。
- `input`（Linux/macOS）：提交时将 CRLF 转为 LF。

### **85. 什么是 `.gitattributes` 与 `eol=lf`？**
**答案：** 声明仓库范围的行尾和二进制文件处理规则，并提交到 Git，跨操作系统强制使用一致的 LF 行尾。

### **86. 什么是 `.gitattributes` 的 `diff=nodiff`？**
**答案：** 标记生成文件（压缩 JS、锁文件），避免 `git diff` 用大量文本差异干扰审查。

### **87. 什么是 `git stash branch <branch>`？**
**答案：** 从创建贮藏时的提交出发创建并检出新分支，然后应用并删除贮藏。

### **88. 什么是 `git stash push -m "message"`？**
**答案：** 保存带描述标签的贮藏，方便在 `git stash list` 中识别。

### **89. 什么是 `git stash show -p`？**
**答案：** 显示贮藏中变更的完整统一差异。

### **90. 什么是 `git stash drop stash@{N}`？**
**答案：** 从栈中永久删除特定贮藏条目。

### **91. 什么是 `git stash clear`？**
**答案：** 删除仓库中的全部贮藏。

### **92. 什么是 `git bisect run <script.sh>`？**
**答案：** 通过执行测试代码并返回退出码 0（正常）或非零（异常）的脚本，自动进行二分查找，在数秒内找到有问题的提交。

### **93. 什么是 `git bisect reset`？**
**答案：** 结束二分查找会话，将工作目录恢复到原始分支 `HEAD`。

### **94. 什么是 `git cherry-pick --abort`？**
**答案：** 取消进行中的拣选操作，恢复命令执行前的仓库状态。

### **95. `git rebase --abort` 与 `--skip` 有什么区别？**
**答案：**
- `--abort`：取消变基，重置到变基前的原始状态。
- `--skip`：完全丢弃当前冲突提交，继续对其余提交变基。

### **96. 什么是 `git merge --abort`？**
**答案：** 取消发生冲突的合并，干净地恢复合并前状态。

### **97. 什么是 `git log -S "string"`（Pickaxe）？**
**答案：** 在提交历史中查找增加或删除了指定文本字符串出现次数的提交。

### **98. 什么是 `git log -G "regex"`？**
**答案：** 在提交历史中查找补丁差异匹配指定正则表达式的提交。

### **99. 什么是 `git log --follow <file>`？**
**答案：** 跨历史文件重命名和移动跟踪文件历史。

### **100. 什么是 `git format-patch -1 <sha>`？**
**答案：** 生成代表单个特定提交、可通过电子邮件发送的补丁文件。

---

## 🔴 **第三部分：GitOps 集成与企业场景（第 101–150 题）**

### **101. 场景：工程师在 10 次提交前误将 AWS 密钥提交到公开 GitHub 仓库。请说明完整修复过程。**
**答案：**
1. **立即轮换密钥：** 60 秒内在 AWS IAM 中使 AWS 访问密钥失效并删除。
2. **清除 Git 历史：**
   ```bash
   git-filter-repo --path-match "secrets.env" --invert-paths
   git push origin --force --all
   ```
3. **联系 GitHub 支持：** 请求人工清除已缓存提交视图的缓存。

### **102. 场景：开发者误运行 `git reset --hard`，丢失了 3 天已提交及未提交的工作。如何恢复？**
**答案：**
- **已提交的工作：** 运行 `git reflog`，找到重置前的提交哈希，再运行 `git checkout -b recovery_branch <commit_hash>`。
- **未提交但已暂存的工作：** 运行 `git fsck --lost-found`，使用 `git cat-file -p <blob_sha>` 检查 `.git/lost-found/other/` 中恢复的悬空 blob。

### **103. 什么是 Git 稀疏检出？**
**答案：** 克隆大型企业单体仓库时，只将特定子目录检出到本地磁盘，节省数 GB 磁盘空间和构建时间。

### **104. 什么是 Git 浅克隆（`git clone --depth 1`）？**
**答案：** 只克隆最近单个提交，不下载历史提交记录，大幅缩短 CI/CD 流水线检出时间。

### **105. 什么是 Git Worktree？**
**答案：** 允许将同一仓库的多个分支同时检出到磁盘上的不同本地目录，无需克隆多个仓库（`git worktree add ../hotfix hotfix-branch`）。

### **106. 什么是 Git LFS（大文件存储）？**
**答案：** 用 Git 仓库内的轻量指针文件替换大型二进制文件（视频、数据集模型、zip 归档），将真正的大型二进制载荷存储到远程 LFS 服务器。

### **107. 什么是 Git 合并策略（Recursive、Ort、Resolve、Octupus）？**
**答案：**
- **Ort（Git 2.34+ 默认）：** 递归合并策略的现代重写版本；速度快得多，冲突检测更好，并自动处理重命名。
- **Octopus：** 在单个合并提交中合并两个以上的父分支。

### **108. 什么是 Git 裸仓库（`git init --bare`）？**
**答案：** *仅*包含 `.git` 数据库、没有任何工作目录文件的仓库，专门用作远程中央服务器枢纽。

### **109. 什么是 Git 补丁（`git format-patch` 与 `git am`）？**
**答案：** 生成兼容电子邮件的纯文本补丁文件，包含提交差异和元数据，通过 `git am` 应用到目标分支。

### **110. 什么是企业 GitOps 仓库架构？**
**答案：**
- **应用仓库：** 包含应用源码、Dockerfile、单元测试。CI 构建容器镜像并推送到 OCI 仓库。
- **GitOps 配置仓库（独立）：** 包含由 ArgoCD 监控的声明式 Helm/Kustomize 环境清单（开发、预发布、生产），强制执行严格 PR 审核并分离关注点。

### **111. Git Pre-Receive 钩子与 Post-Receive 钩子有什么区别？**
**答案：**
- `pre-receive`：引用更新前在远程服务器运行；可拒绝违反分支保护规则或包含未签名提交的推送。
- `post-receive`：推送完成后运行，触发 CI/CD webhook。

### **112. 什么是 Git 提交钩子（`commit-msg`）？**
**答案：** 在本地创建提交前验证提交消息结构（强制约定式提交：`feat:`、`fix:`）。

### **113. 什么是 `git maintenance`？**
**答案：** 运行后台优化任务（预获取远程数据、打包松散对象、写入提交图），保持大型仓库快速运行。

### **114. 什么是 Git 提交图（`.git/objects/info/commit-graph`）？**
**答案：** DAG 提交图结构的二进制缓存文件，可使大型仓库中的 `git log --graph` 加速 10 倍以上。

### **115. 什么是 Git 多包索引（MIDX）？**
**答案：** 将多个 `.pack` 包文件索引到单一索引结构中，加快 GB 级仓库的对象查找。

### **116. 什么是 Git 服务端对象配额？**
**答案：** 服务端钩子，拒绝推送单文件超过大小阈值（例如 $> 100\text{MB}$）的提交。

### **117. 什么是 GitHub 合并队列？**
**答案：** 按顺序测试并合并 PR 的自动化队列，防止多个 PR 重叠合并导致 `main` 分支损坏。

### **118. 什么是 GitHub 分支保护中的必需审核者？**
**答案：** 强制 PR 在合并前必须获得至少 $N$ 个指定代码所有者（`CODEOWNERS`）批准。

### **119. 什么是 `CODEOWNERS` 文件？**
**答案：** 声明哪些团队或用户拥有仓库中特定路径和文件，自动将其添加为必需 PR 审核者。

### **120. 什么是 GitHub Dependabot 自动拉取请求？**
**答案：** 检测到安全漏洞时，自动创建升级依赖版本的 PR。

### **121. 什么是 Renovate Bot 配置（`renovate.json`）？**
**答案：** 声明式依赖自动化工具，支持正则管理器、自动合并非破坏性补丁发布以及自定义计划。

### **122. 什么是 Semantic Release 自动版本管理？**
**答案：** 在 CI 中解析约定式提交消息，确定 SemVer 升级（`feat:` $\rightarrow$ MINOR，`fix:` $\rightarrow$ PATCH，`BREAKING CHANGE:` $\rightarrow$ MAJOR），并自动发布 GitHub 版本。

### **123. 什么是 Release Please？**
**答案：** Google 发布工具，根据提交历史维护一个持续存在的“发布 PR”，包含变更日志更新和版本升级。

### **124. 什么是 Git GPG 密钥到期与续期？**
**答案：** 更新 GPG 密钥的到期日期（`gpg --edit-key <KEY_ID> expire`），并向 GitHub 重新上传公钥，以保持提交的已验证徽标。

### **125. 什么是 Git 2.34+ 中的 SSH 提交签名？**
**答案：** 使用现有 SSH 密钥对（`git config gpg.format ssh`）为提交进行密码学签名，无需配置 GPG 密钥。

### **126. 什么是 Git Credential Manager（GCM）？**
**答案：** 安全凭据助手，将 OAuth 令牌存储到操作系统凭据存储（Windows Credential Manager、macOS Keychain），并支持 2FA/SSO。

### **127. 什么是 Git 交互式添加（`git add -p`）？**
**答案：** 允许交互式暂存已修改文件中的单个差异块，构造原子提交。

### **128. 什么是 Git 补丁模式（`git checkout -p` / `git reset -p`）？**
**答案：** 交互式丢弃或取消暂存单个代码块，不修改文件其他部分。

### **129. 什么是 Git Commit 的 `--no-verify` 标志？**
**答案：** 绕过本地 pre-commit 和 commit-msg 钩子（`git commit -m "msg" --no-verify`）。*请极其谨慎地使用。*

### **130. 什么是 Git Push 的 `--no-verify` 标志？**
**答案：** 推送期间绕过本地 pre-push 钩子。

### **131. 什么是 Git Refspec（`refs/heads/*:refs/remotes/origin/*`）？**
**答案：** 在 `.git/config` 中将远程引用映射到本地跟踪引用。

### **132. 什么是 Git 强制推送租约失败（`stale info`）？**
**答案：** 其他工程师在你上次获取后推送了远程分支时发生；`--force-with-lease` 阻止推送，避免覆盖对方的工作。

### **133. Git 悬空 Blob 与不可达提交有什么区别？**
**答案：**
- **悬空 Blob：** 通过 `git add` 创建、但从未被任何提交引用的 blob。
- **不可达提交：** 从任何分支顶端或标签都无法到达的提交（例如执行 `git reset --hard` 后）。

### **134. 什么是 Git 对象清理到期（`git gc --prune=now`）？**
**答案：** 立即强制从磁盘清除全部不可达松散对象，而不是等待默认的 14 天宽限期。

### **135. 什么是 Git Reflog 到期（`git reflog expire --expire=now --all`）？**
**答案：** 立即清除全部 reflog 历史，使无引用提交符合立即垃圾回收的条件。

### **136. 什么是 Git 子模块取消初始化（`git submodule deinit -f <path>`）？**
**答案：** 注销子模块并清空其工作目录文件，但不删除 `.gitmodules`。

### **137. 什么是 Git 子模块同步（`git submodule sync`）？**
**答案：** 将 `.gitmodules` 中声明的子模块远程 URL 变更同步到 `.git/config`。

### **138. 什么是 Git 子树拆分（`git subtree split --prefix=<path> -b <branch>`）？**
**答案：** 将单体仓库中某个子目录的完整历史提交记录提取到独立分支。

### **139. 什么是 Git 远程重命名（`git remote rename origin old-origin`）？**
**答案：** 重命名远程别名，并更新全部相关远程跟踪分支。

### **140. 什么是 Git 远程 Set-URL（`git remote set-url origin <new-url>`）？**
**答案：** 更新已配置远程的获取和推送 URL。

### **141. 什么是 Git Config 的 `--show-origin`？**
**答案：** 显示每个 Git 配置项在磁盘上定义它的确切配置文件。

### **142. 什么是 Git 安全目录（`safe.directory`）？**
**答案：** Git 2.35.2+ 的安全设置，阻止在其他操作系统用户账户拥有的仓库中执行操作，以防止权限提升。

### **143. Git Credential Helper 的 Store 与 Cache 有什么区别？**
**答案：**
- `store`：将明文凭据以未加密形式持久化到 `~/.git-credentials`。
- `cache`：在内存中缓存凭据，时长可配置（默认 15 分钟）。

### **144. 什么是 Git 环境变量 `GIT_DIR`？**
**答案：** 覆盖 `.git` 元数据仓库目录的位置。

### **145. 什么是 Git 环境变量 `GIT_WORK_TREE`？**
**答案：** 覆盖工作树根目录。

### **146. 什么是 Git 环境变量 `GIT_AUTHOR_NAME` 与 `GIT_COMMITTER_NAME`？**
**答案：** CI 脚本创建提交时，覆盖作者和提交者身份元数据。

### **147. 什么是 Git 环境变量 `GIT_SSH_COMMAND`？**
**答案：** 指定自定义 SSH 参数或私钥文件（`GIT_SSH_COMMAND="ssh -i ~/.ssh/deploy_key -o StrictHostKeyChecking=no"`）。

### **148. 什么是 Git 协议 v2？**
**答案：** 现代服务端通信协议，允许客户端过滤引用，在具有数百万标签的大型仓库中执行 `git fetch` 时减少带宽使用。

### **149. 什么是 Git 钩子目录自定义（`core.hooksPath`）？**
**答案：** 将 Git 钩子从 `.git/hooks/` 重定向到受版本控制的仓库目录（`.husky/` 或 `.githooks/`），以便团队成员共享钩子。

### **150. 什么是企业版本控制分支与发布策略？**
**答案：**
1. **主干开发：** 短期功能分支（$< 1$ 天）通过带强制 CI 测试的 PR 合入 `main`。
2. **自动语义化发布：** 约定式提交生成 SemVer 标签和变更日志。
3. **签名提交：** 受保护分支强制执行密码学验证。
4. **GitOps 晋升：** 独立 GitOps 配置仓库通过 ArgoCD 驱动向 Kubernetes 持续部署。
