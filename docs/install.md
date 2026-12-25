# 安装 Flow Next

本页适用于 **v0.1.0-beta.1 · Linux x86-64**。需要 Bash、Git、curl、tar 和 sha256sum。无需安装 Go。暂不提供 macOS、Windows 或其他架构的程序。

## 1. 下载和验证

从 [GitHub Release](https://github.com/nextagentlab/flow-next/releases/tag/v0.1.0-beta.1) 取得对应版本。GitHub 自动提供的 Source code 归档仅含公开文档。以下各段在同一个 Bash 终端运行。先核对发布者和版本，再执行命令。

```bash
set -euo pipefail
[[ "$(uname -s)-$(uname -m)" == Linux-x86_64 ]] || { echo "Requires Linux x86-64"; exit 1; }
version=v0.1.0-beta.1
name="flow-next-$version-linux-amd64"
url="https://github.com/nextagentlab/flow-next/releases/download/$version"
download=$(mktemp -d)
cd "$download"
curl -fL -O "$url/$name.tar.gz"
curl -fL -O "$url/$name.tar.gz.sha256"
printf '%s  %s\n' cf230486b45d3794ef983418c3c8df0867e6d6e05fa97601a81108f614b57ccf "$name.tar.gz" | sha256sum -c -
sha256sum -c "$name.tar.gz.sha256"
tar -xzf "$name.tar.gz"
cd "$name"
sha256sum -c SHA256SUMS
expected=fd75266c07f5c946526f3e3dc97f22d64a5052dd
test "$(cat source-revision)" = "$expected"
cli="$PWD/flow-next"
"$cli" version
"$cli" provenance
```

应显示 Flow Next v0.1.0-beta.1，revision 与上面的 expected 完全相同，dirty=false。出现错误立即停止。SHA-256 可检测下载差异，本版未附独立签名。保留同目录中的程序、SHA256SUMS 和 source-revision。

## 2. 安装到已有 Git 项目

先备份项目并暂停并发写入。将路径和项目标识替换成自己的值。在有空格或中文的目录中也请使用简单的英文仓库标识。

```bash
project="/path/to/example-app"
git -C "$project" remote get-url origin
"$cli" install --project "$project" --repo-name example-app --expect-revision "$expected"
```

确认预览的路径和范围后执行：

```bash
"$cli" install --project "$project" --repo-name example-app --expect-revision "$expected" --apply
"$cli" doctor --project "$project"
git -C "$project" status --short
cd "$project"
.flow-next/bin/flow-next status
```

若使用其他远程，请给两条安装命令加上 `--remote 实际名称`。Git 未跟踪提醒用于提示备份，不代表安装失败。实际成功输出包括 `deployment: SUCCESS`。

## 3. 项目里有什么变化

- 项目根 AGENTS.md 加入工作流入口，已有 CLAUDE.md 增加引导。
- 写入轻量 Skill 入口 `.agents/skills/flow-next/SKILL.md`。
- 默认的 `.flow-next/` 目录保存可执行程序、版本记录、方法资料和项目数据。安装后请补充 PROJECT.md、CONTEXT.md、workflow/risk-policy.md 中的项目约束。
- 本地项目数据可能包含敏感内容。提交前检查 Git 变更，按项目权限备份配置、历史和治理证据，勿直接上传整个目录。
- 查看[第一个任务](usage.md)，或在项目根运行 `.flow-next/bin/flow-next howto`。

## 4. 升级和恢复

仅对已有 Flow Next 项目使用 upgrade。先保存旧包及治理数据备份，再对**新发行包**重复第 1 步，用该版本说明里的新 expected 和新 cli 运行：

```bash
"$cli" upgrade --project "$project" --expect-revision "$expected"
# 确认预览后
"$cli" upgrade --project "$project" --expect-revision "$expected" --apply
"$cli" doctor --project "$project"
"$project/.flow-next/bin/flow-next" provenance
```

若安装时使用 `--governance`，检查和升级时也要指定相同目录名。成功后旧包会被清理。升级失败时核对恢复提示，恢复不完整请停止写入并保留现场。不要手工覆盖程序、修改校验和或直接删除工作流目录。
