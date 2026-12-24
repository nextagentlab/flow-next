# Workflow Next

**让 AI 编程助手始终知道下一步该做什么。**

A lightweight, local-first development workflow for AI coding agents.

Workflow Next 为 Git 项目记录任务范围、方案、验证和审批。换会话后，开发者和编程助手能从上次的进度继续，并检查已有评审和测试是否仍对应当前代码。

[安装和升级](docs/install.md) · [使用示例](docs/usage.md) · [更新日志](CHANGELOG.md) · [安全反馈](SECURITY.md)

## 为什么使用

- **多人并行**　通过任务认领和路径互斥协调修改范围。实际写入保护取决于项目接入的检查。
- **独立评审**　实施前核实方案，实施后对照需求和代码检查。独立评审需要宿主支持可核验的独立会话。
- **版本可追溯**　将验证结果与 Git 提交关联，代码变化后重新判断证据是否可用。
- **本地运行**　无需额外数据库、常驻服务或 Go 开发环境。任务记录由项目自己维护。

## 快速体验

首个公开版本尚在准备中。发布后，请从 本仓库的 Releases 页面 下载 `workflow-next-vX.Y.Z.tar.gz` 和同名 `.sha256` 文件。GitHub 自动提供的 Source code 归档是本仓库的文档快照，不含可执行程序。

按[安装说明](docs/install.md)校验并安装后，在目标项目根目录运行：

```sh
.governance/bin/workflow-next doctor
.governance/bin/workflow-next status
```

然后告诉你的编程助手：

> 请使用 Workflow Next，为搜索列表增加“清空筛选”。保留排序，只处理筛选条件。先给出方案，等我确认后再改代码。

已有任务可直接说“继续任务 42，先告诉我目前缺什么”。也可以查看 [CLI 用法与退出码](docs/usage.md)。

## 支持范围

首发计划提供 macOS Apple Silicon 和 Linux x86-64 预编译程序。需要 Git、已配置远程的 Git 工作区，以及能运行本地命令的编程助手。工具自身在本地运行，你选择的模型、宿主和外部服务可能产生费用或传输数据。

## 许可与反馈

个人、团队和企业均可免费使用，包括商业项目。引擎闭源。正式许可条款与第三方声明将在首发时一并提供。

普通问题通过 本仓库的 Issues 页面 反馈。请勿上传私有仓库内容、凭据、原始会话或治理账本。
