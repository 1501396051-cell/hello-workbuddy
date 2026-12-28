# hello-workbuddy

我的第一个 GitHub 仓库：测试与练手用。我的世界我做主。

## 这个仓库是干嘛的

用来记录和学习 GitHub 的日常操作，顺便测试各种工具能不能正常协作。

## 已完成的小实验

- [x] 创建仓库
- [x] 授权并安装 WorkBuddy 的 GitHub 连接器
- [x] 通过连接器创建测试 Issue（#1）并发表评论
- [x] 初始化 README（就是你现在看到的这个文件）

## 接下来可以玩什么

- 开一个分支，改点东西，再提个 Pull Request
- 试试 GitHub Actions，让仓库自动跑点小任务
- 把平时练手的代码、笔记慢慢搬进来

## 更新记录

### 2026-12-28：CI 升级至 Node 24 运行时

- 升级 `actions/checkout`：v4 → v7。
- 升级 `DavidAnson/markdownlint-cli2-action`：v19 → v25。
- 原因：消除 Actions 日志中的 Node.js 20 弃用警告。
- 验证：CI #5 全部 8 个步骤通过，annotations 为空。
- 影响：基础检查与严格 markdownlint 检查继续生效，流程不变。

---

由 WorkBuddy 于 2026-12-28 初始化。
