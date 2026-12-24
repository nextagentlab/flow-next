# 安装、检查和升级

> **文档预览** · v0.1.0-preview.1 不含程序。以下示例适用于后续二进制发行版，请勿将本版文档归档当作安装包。

## 1. 获取可信发行包

从 [Releases](https://github.com/autoseekai/workflow-next-releases/releases) 选择带二进制附件的版本，下载发行压缩包和对应的 `.sha256` 文件到一个空目录。核对发布者、版本和发布说明中的 **Engine revision**。如提供签名，先按发布说明验证签名。摘要本身不能证明发布者身份。

以下命令使用 Bash。在同一个终端中执行。将示例版本改为下载的版本，按提示输入发布说明中的 40 位引擎提交号，不能使用公开文档仓的 Git 提交号。

```bash
set -euo pipefail
version=v0.1.0
archive="workflow-next-$version.tar.gz"
read -r -p 'Engine revision: ' expected
[[ "$expected" =~ ^[0-9a-f]{40}$ ]]
check_sums() {
  if command -v sha256sum >/dev/null; then sha256sum -c "$1"; else shasum -a 256 -c "$1"; fi
}
check_sums "$archive.sha256"
tar -xzf "$archive"
cd "workflow-next-$version"
check_sums SHA256SUMS
test "$(cat source-revision)" = "$expected"
case "$(uname -s)-$(uname -m)" in
  Darwin-arm64) cli="$PWD/workflow-next-darwin-arm64" ;;
  Linux-x86_64) cli="$PWD/workflow-next-linux-amd64" ;;
  *) echo '当前系统没有对应的发布程序' >&2; exit 1 ;;
esac
chmod +x "$cli"
info=$("$cli" provenance)
printf '%s\n' "$info"
grep -Fx "revision=$expected" <<<"$info"
grep -Fx 'dirty=false' <<<"$info"
```

出现错误立即停止。保留解压目录中的两个程序、SHA256SUMS 和 source-revision。若 macOS 阻止运行，请确认下载来源及签名状态，联系维护者，不要关闭系统安全保护。

## 2. 首次安装

目标必须是已有 Git 仓库的根目录。先确认可恢复当前工作区，暂停并发写入。把路径和项目标识改成实际值。

```bash
project="/path/to/example-app"
git -C "$project" remote get-url origin
"$cli" install --project "$project" --repo-name example-app --expect-revision "$expected"
```

确认预览的路径与范围后执行：

```bash
"$cli" install --project "$project" --repo-name example-app --expect-revision "$expected" --apply
"$cli" doctor --project "$project"
git -C "$project" status --short
```

若远程名不是 origin，给两条 install 命令都加上 `--remote 实际名称`。自定义目录用 `--governance 目录名`，以后项目模式的检查、升级也要传同一个名称。

默认安装位置与影响：

- 项目根的 AGENTS.md 增加受管段，已有 CLAUDE.md 会加入引导。保留受管段外的项目说明。
- 项目根安装轻量入口 `.agents/skills/workflow-next/SKILL.md`。
- `.governance/` 保存 CLI、版本、项目清单、规则和治理记录。首次使用前补充 PROJECT.md、CONTEXT.md、workflow/risk-policy.md。
- 根据项目权限决定哪些文档和配置应纳入 Git。治理数据可能包含内部信息，请单独备份，不要直接推送到公共仓库。

## 3. 已安装项目升级

重新完成第 1 步，用**新包里的程序**运行升级。不要对已有治理目录重新 install。先保存旧发布包和治理数据备份，成功升级后本地旧包可能被清理。

```bash
project="/path/to/example-app"
"$cli" upgrade --project "$project" --expect-revision "$expected"
# 核对预览后再执行
"$cli" upgrade --project "$project" --expect-revision "$expected" --apply
"$cli" doctor --project "$project"
"$project/.governance/bin/workflow-next" provenance
```

已有独立治理仓时改用下列命令。此模式只更新指定治理根。

```bash
root="/path/to/governance-repo"
"$cli" upgrade --root "$root" --expect-revision "$expected"
"$cli" upgrade --root "$root" --expect-revision "$expected" --apply
"$cli" doctor --root "$root"
```

## 4. 核验和恢复

- 检查实际程序的 revision、dirty=false、doctor 结果和最新的 `bin/deployments/*.json`。doctor 的 Git 跟踪警告需要核对备份。
- 发布包校验失败时重新下载完整附件，不要手改摘要。工作流中断后先用 status、next 核对既有状态。
- 升级校验失败时安装器尝试恢复。若提示恢复不完整，停止写入，保留报错与恢复目录。
- 换机先恢复项目配置、说明、规则和治理数据，再执行 upgrade。Git 不保存的空目录可补建，丢失的任务、审批和证据无法自动重建。
- 版本回退前在隔离副本验证旧版本能读取现有数据。不要直接删除治理目录或把旧程序覆盖到工作中的项目。
