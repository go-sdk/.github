# Go SDK 发布手册

适用于 `go-sdk` 组织下九个独立的 Go SDK 仓库，以及最后同步依赖的 `example`。每次以实际的
`go.mod`、远端分支和工作流为准，不复用上一轮的版本号、提交或 Run ID。

## 下次怎么引用

全量发布时，可直接引用本文件并发送：

> 按《Go SDK 发布手册》发布全部九个 SDK。把 Go 依赖升级到当前兼容的最新版本，授权所需的签名提交、打新 Tag、推送 `master` 和 Tag，以及由此触发的 CI、GitHub Release 和 `server` 的 Buf 发布。逐仓验收通过再继续。最后更新 `example` 两个 Go 模块的全部依赖，提交并推送 `master`，不打 Tag。遇到失败、范围冲突或需要破坏兼容时停下报告。

只处理示例时，可发送：

> 按《Go SDK 发布手册》的 `example` 一节更新全部 Go 依赖，签名提交并推送 `master`，等待本次触发的 Actions；不打 Tag，不发布其他仓库。

部分发布时，列出目标仓库及是否同步 `example`。只引用文档或只要求预检、更新依赖，不等于授权提交、打 Tag 或推送。授权不包含本地运行测试、启动应用、部署或迁移。

## 依赖与顺序

全量发布默认严格串行，前一仓库通过验收后才处理下一仓库：

`core` -> `database` -> `server` -> `taskkit` -> `app` -> `certkit` -> `camoufox` -> `qbot` -> `weclawbot` -> `example`（只推分支）

- `core` 不依赖其他组织内 Go 模块；`database`、`server`、`taskkit`、`certkit`、`camoufox`、`qbot`、`weclawbot` 各自依赖 `core`。
- `app` 依赖 `core`、`database`、`server` 和 `taskkit`。同级仓库之间没有依赖，默认顺序便于逐个验收和恢复。
- `example` 根模块直接依赖 `app`、`core`、`database` 和 `server`，通过 `app` 间接依赖 `taskkit`；`pb` 子模块直接依赖 `server`。不为 `example` 或 `pb` 打 Tag。
- 若依赖图发生变化，按各仓库实际 `go.mod` 重排。部分发布可复用已验收的上游版本；发现必须补发未授权的上游或循环依赖时，先停下确认，不扩大范围。

## 发布前预检

以下命令在目标仓库根目录分步执行，不把整份手册当作脚本运行。

1. 逐仓阅读 `AGENTS.md`、`PROJECT_MAP.md`、`README.md`、`Makefile` 和 `.github/workflows/golang.yml`（如果存在），核对嵌套模块、`go.work`、`vendor`、`replace` 和 `exclude`。按实际仓库确认工具链、签名、钩子、远端身份和分支/Tag 保护规则，不绕过保护。
2. 用 `git status --short --branch`、`git diff`、`git diff --cached` 区分三个状态，确认无关改动及其暂存状态原样保留。对比分支与远端，审查本次推送和新 Tag 会包含的全部提交；不能只看最后一个依赖提交。必要时用 `git fetch --no-tags origin` 更新本地跟踪引用，不自动 `pull`、合并或重置。
3. 在授权访问远端后核对 `origin` 的 fetch/push 目标和 GitHub 仓库权限，记录远端 `master` SHA、已有 Tag、上次已发布版本和拟发目标。冲突、分叉、脏工作区无法隔离、权限不足或工作流停用时，先报告。不要把令牌、密钥或带凭据的 URL 写入记录。
4. 兼容的依赖同步默认在原主、次版本内递增 patch，版本号按远端稳定 SemVer 和已占用的 Tag/Release 确定，并校验本地同名 Tag。不跨主版本、不使用已撤回版本、不自动改 `go` / `toolchain` 声明；需要破坏兼容或改变最低 Go 版本时先确认。没有本轮要发布的变更，就报告跳过，不重复发版。

预检可用以下命令（远端查询不写远端）：

```sh
git status --short --branch
git diff --stat
git diff --cached --stat
git ls-remote --refs origin refs/heads/master 'refs/tags/v*'
```

## 每个 SDK 的发布步骤

### 1. 更新与本地验证

- 在当前仓库的临时副本或隔离的模块文件中，用 `GOWORK=off go list -mod=readonly -m -u -json all` 查询当前依赖图的可用版本。按已有模块路径选择最新兼容版本，用 `go get 模块路径@明确版本` 更新后 `go mod tidy`；组织内依赖必须使用已经验收的确切 Tag，不靠本地 `replace` 或未发布的分支。
- 核对直接与间接依赖、版本约束和最终解析结果；不要为了更新只在远端传递图出现、又不被当前模块使用的依赖，强行新增 `require`。保留 SQLite 源模块 `go.mod` 要求的 `modernc.org/libc` 配套版本。`camoufox` 的 Playwright Go 包、驱动和远端协议必须配套，保留已存在的 `replace` / `exclude` 并复核依赖图；下游不会继承这两条规则。
- 依赖升级默认只改 `go.mod`、`go.sum` 及目标子模块对应文件。除非另行授权，不动源码、协议、生成结果、CI、本地 `go.work` 或 `vendor`。有其他明确纳入的发布改动时单独审查。
- 用 `GOWORK=off` 执行项目 `make lint`、`go mod verify` 及纯编译（一般为 `go build -mod=readonly ./...`；有约定入口时使用项目入口）。`make lint` 会执行 `go mod tidy`，因此之后再核对落盘版本、`git diff --check` 和 `git diff --cached --check`。不运行本地测试、示例或服务；如模块跟踪并实际使用 `vendor`，另核对该模式，不能用 `-mod=readonly` 代替。

### 2. 提交并先验证分支

只暂存授权文件，复核暂存差异，按仓库要求签名提交，依赖变更可用 `build(deps): update Go module dependencies`。记录完整提交 SHA。暂存区如已有无关改动，必须在保留其暂存状态的前提下隔离提交，做不到就停下。保留签名与校验钩子，不修改持久 Git 配置。

推送前重新确认远端基线没有变化、工作区无意外改动、提交可快进。变量 `repo` 是仓库短名，`commit` 是已审查的完整 SHA，`tag` 是确认的新版本（格式 `vX.Y.Z`）。以下分支推送命令仅在得到明确授权后执行：

```sh
git -c remote.origin.mirror=false push --no-follow-tags origin "${commit}:refs/heads/master"
git ls-remote --refs origin refs/heads/master
```

确认远端分支指向该 SHA。对本次实际推送的新提交，先等待同一 SHA 的 `master` 工作流通过，避免在分支检查失败前就公开新版本。若候选提交已在远端，核对该提交现有的分支检查，不重复推送。分支上的 `release` Job 按设计跳过，不等于 Tag 发布成功。

### 3. 创建并推送新 Tag

分支门禁通过后，重新确认远端 `master` 指向候选 SHA、同名 Tag/Release 未被占用，再创建附注 Tag；仓库要求签名 Tag 时使用 `git tag -s`。只向 `origin` 推指定 Tag，不使用 `--tags`、`--follow-tags`、镜像或强推。

```sh
git tag -a -m "$tag" "$tag" "$commit"
git rev-parse "${tag}^{commit}"
```

确认上述结果等于计划 SHA 后再执行：

```sh
git -c remote.origin.mirror=false push --no-follow-tags origin "refs/tags/${tag}:refs/tags/${tag}"
git ls-remote --tags origin "refs/tags/${tag}" "refs/tags/${tag}^{}"
```

附注 Tag 的对象 SHA 与提交 SHA 不同；用远端 `^{}` 行核对实际提交。已有的远端 Tag 不覆盖、不重打、不删除。

### 4. 等待 Actions 与验收

SDK 的 `Golang` 工作流由 `master` 或 `v*` Tag 的 push 触发。用目标仓库、工作流、事件、完整 SHA 和发起引用区分两个 Run，不能拿同一 SHA 的分支 Run 当成 Tag Run：

```sh
gh run list --repo "go-sdk/$repo" --workflow golang.yml --event push --commit "$commit" \
  --json databaseId,headBranch,headSha,status,conclusion,url
```

选出与 `master` 或本次 `tag` 对应的 Run ID；引用不明确时在 Actions 页面核对。记录 ID 后等待并检查 Job：

```sh
gh run watch "$run_id" --repo "go-sdk/$repo" --interval 15 --exit-status
gh run view "$run_id" --repo "go-sdk/$repo" --json headBranch,headSha,status,conclusion,jobs,url
```

放行条件：

1. Tag Run 结束且为 `success`，`test` 和 `release` Job 成功。`release` 由 CI 创建 GitHub Release、生成说明并预热 Go Proxy；不在本地重复执行 `gh release create`。用 `gh release view "$tag" --repo "go-sdk/$repo"` 确认同名 Release 已正式发布。
2. `server` 的 `buf` Job 在分支和 Tag 上都会运行，分别发布 `buf.build/go-sdk/server` 的 `master` 和对应版本 label；两次均须核对对应 Job，Tag 发布后确认 BSR 版本 label 可解析。这是推送的远端副作用，不手工补推。`database` 的 CI 包含临时数据库测试；`certkit` 的公开 CA 测试允许失败，不能将工作流成功等同于该项通过。
3. 从全新临时模块及空模块缓存，通过官方 Go Proxy 下载本次精确版本，启用默认公共校验服务，不回退 `direct`、不关闭校验。确认退出码为零、JSON 中版本匹配且无 `Error`。仅 GitHub 有 Tag 或 Release 不构成此项通过。

```sh
(
  set -eu
  verify_dir=$(mktemp -d)
  cd "$verify_dir"
  export GOWORK=off GOTOOLCHAIN=local GOFLAGS=
  export GOPROXY=https://proxy.golang.org GONOPROXY=none
  export GOSUMDB=sum.golang.org GONOSUMDB=none
  export GOMODCACHE="$verify_dir/modcache"
  go mod init release-check.invalid
  go mod download -json "github.com/go-sdk/${repo}@${tag}"
)
```

记录验证结果，并只清理本次生成的临时目录。以上门禁通过后，才能将该 SDK 的确切版本交给下游。

## example：更新依赖，只推分支

1. 在已确认上游版本可下载后，先以 `GOWORK=off` 更新并整理 `pb`，再更新并整理根模块。核对两处 `server` 版本一致、根模块选中了计划中的 `app`、`core`、`database` 和传递依赖，保留 `replace github.com/go-sdk/example/pb => ./pb`，不查询或抬高这个本地替换的版本。只更新 `go.mod`、`go.sum`、`pb/go.mod` 和 `pb/go.sum`；本次没有 Proto 变更时不动 `buf.lock`、生成代码或 OpenAPI。
2. 两个模块都运行 `go mod verify`，用 `GOWORK=off make lint` 和 `GOWORK=off GOFLAGS=-mod=readonly make build` 验证并检查差异。必要时用 `BIN_DIR` 将构建产物放进本次临时目录，不启动二进制、不执行迁移。
3. 只签名提交授权的文件，只快进推送 `origin/master`，使用 `--no-follow-tags`，不创建、推送或删除任何 Tag。用推送前后本地/远端 Tag 清单和远端 `master` SHA 验证结果。
4. 按提交 SHA 查看实际触发的 Actions（例如 GitHub 托管的 CodeQL 或 Dependency Graph）；不假定每次都触发，也不按 SDK 的 Tag 工作流查找。等待本次预期检查结束，按实际状态报告；未观察到运行不能写成检查通过。

## 失败、恢复与交付

- 新 Run 可能延迟出现，按合理间隔等待并有界重试。若 CI 失败、取消、超时，或 Release、Buf、Go Proxy 任一必需项缺失，停止后续仓库的提交、打 Tag 和推送。短暂网络错误可重试查询或下载，校验和不匹配则立即停下排查。
- 推送中断、失败或超时，先重新查远端引用及制品，不能假设什么都没写入。恢复前核对已到达的步骤和 SHA：分支已推但没打 Tag 则从分支检查继续；Tag 已在远端则从对应 Run 和制品验收继续。CI 可能已创建 Release 或更新 Buf label，即使整个 Run 失败；先查清外部状态，获得确认后再决定是否重跑。
- 公开 Go 版本可能在 GitHub Release 完成前就被代理缓存，不能靠移动或删除 Tag 回滚。需要修复时保留原版本，经确认后用新的修复提交和新版本，必要时在后续版本声明 `retract`。分支回退也需另行确认，使用补偿提交，不强推。
- 交付时记录仓库、旧版本/目标版本、完整 SHA、分支与 Tag Run ID/链接、Release、Buf（如适用）和 Go Proxy 结果。说明本地 lint、编译、测试与 CI 测试各自结果，列明保留的版本约束、未验证行为和暂停位置。最后复查 `git status`、`git diff`、`git diff --cached` 及实际远端引用。

参考：[Go Modules Reference](https://go.dev/ref/mod)、[Go 模块发布](https://go.dev/doc/modules/publishing)、
[Git 远端引用查询](https://git-scm.com/docs/git-ls-remote)、[GitHub CLI Actions](https://cli.github.com/manual/gh_run_list)。
