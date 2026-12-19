# RawMark 项目指引

适用于整个仓库，包括 `web/`。通用执行、委派和授权规则遵循当前 Pi 用户目录的全局 `AGENTS.md`。新会话先读根目录 `MEMORY.md`，核对当前分支、工作区差异和目标版本，尤其要分清本机部署与 Gitea 交付所用的源码。

RawMark 是单用户自托管的浏览器 Markdown 笔记应用，提供即时预览和源码编辑，不提供多人协作或公开分享。正式 Go 程序内嵌前端与公开示例，运行只需文件系统和内置 SQLite。另交付 Linux 双架构镜像及静态 demo。

产品范围见 [README](README.zh-CN.md)，用户行为见[使用指南](docs/guide.zh-CN.md)，分层和工具见[开发指南](docs/development.zh-CN.md)，协议见 [API 文档](docs/api.zh-CN.md)，数据、代理、回退和交付见[部署指南](docs/deployment.zh-CN.md)。相关行为或契约变更时同步对应中英文文档。

## 代码与数据流

| 入口 | 职责和变更边界 |
| --- | --- |
| `cmd/rawmark/main.go`、`cmd/rawmark/examples.go` | 环境、启动恢复、存储、后台任务和 HTTP 生命周期。`deploy/embed.go` 嵌入 `deploy/data/vault`。仅在空且未初始化的实例创建一次示例，已有账户或非空 vault 不补建。模板目录不可挂作可写数据卷。 |
| `internal/api/`、`internal/auth/`、`internal/store/` | `api.go` 注册 `/api/v1`，`protocol.go` 定义响应，`authentication.go` 区分身份。auth 使用 Argon2id 校验密码，store 通过 modernc SQLite 持久化实例状态和资源票据。 |
| `internal/vault/` | Markdown 文件是正文真源。统一处理路径、revision、同目录临时文件原子替换、移动、链接、图片、导入导出和回收站。进程内写锁不能约束外部编辑器。 |
| `internal/watch/`、`internal/search/`、`internal/events/` | fsnotify 配合定期全扫。快照变化触发索引更新并广播文件事件，索引事务成功后另发 `indexed`。不能把收到文件事件当作索引已更新。 |
| `internal/backup/`、`internal/i18n/` | `archive.go` 校验归档，`restore.go` 负责恢复和回退。消息 ID、参数及错误链保留到 HTTP 边界再翻译。 |
| `web/src/main.ts`、`web/src/App.vue` | 装配 Vue、Pinia、路由、语言、外观和 PWA。`router/`、`pinia/stores/`、`http/` 分别管理守卫、共享状态和请求。 |
| `web/src/pages/workspace/`、`web/src/pages/settings/` | `workspace.ts` 管文档、保存队列和事件，`editor/` 管 CodeMirror 6，`drafts.ts` 管 IndexedDB 恢复草稿。设置弹窗及其私有逻辑归 settings。 |

### 正文、保存和身份

- 每篇笔记保留独立 `EditorState`。保存取 Markdown 原文，切换标签、预览、语言、插件和身份时保护未保存内容。重配编辑器时保留选区、撤销历史和滚动位置。
- GET 笔记返回原文和强 ETag。PUT 更新用 `If-Match: "rev"`，冲突返回 412、`code=41200` 和 `data.rev`。新建用 `If-None-Match: *`，已存在返回 409。省略条件会无条件覆盖。代理须保留强 ETag、条件头及 `Cache-Control: no-store, no-transform`。
- 同一文件串行保存。412 进入冲突或已删除状态，由用户处理。只在对应内容同步成功后清草稿。外部事件不得覆盖脏文档或正在保存的内容。刷新和 PWA 更新在 `flushAll()` 后仍须检查 `readyToReload()`。
- 普通 JSON 响应使用真实 HTTP 状态及 `{ code, data, message }`，成功 `code=0`。原文、下载、WebSocket、204 和 OpenAPI 不套该包装。改路由或协议时同步 `internal/api/openapi.json`、调用方和覆盖测试。
- 普通受保护接口只接受 Bearer，主令牌不可进入 Cookie 或 URL。浏览器会话 `rms_` 和 read/write API token `rm_` 分权，库中只存摘要。只读 token 允许 `POST /export`，API token 不管理账户、令牌、维护或票据。图片、字体、插件和浏览器 WebSocket 使用绑定用途与父会话的票据，插件还绑定 ID 和版本，事件握手票据单次消费。防止票据进入 Referer、代理日志或缓存。
- 以 `/auth/me` 恢复权限。请求、工作区事件和异步资源必须校验会话归属，保留 `sessionVersion`、取消和 `workspaceEpoch` 检查。旧响应或旧 401 不影响新身份。403 和当前密码错误保留身份，退出待服务端撤销成功再清本地状态。

### 前端约定

- Vue 3 SFC 用 Composition API 和 TypeScript。`@` 指向 `web/src`，`@@` 指向 `web/src/common`。私有实现跟随 `pages/<module>/`，共享代码放 `common/`，禁止反向依赖页面。共享组件用 `common/components/<PascalCaseName>/index.vue`，其他文件沿用 kebab-case。页面、路由、store、组合函数和工具的专项约定见 `.agents/skills/` 下对应的 `v3-*` 技能。
- 接口放 `common/apis/<resource>/index.ts` 与 `type.ts`，直接导出 `*Api` 函数，类型用 `import type`。`request<T>` 默认返回完整包装，业务读 `.data`。原文和下载用 `returnResponse: true`，普通 204 返回 void。请求层或 `errorOwner: 'caller'` 指定的调用方负责一次提示，失败继续 reject。不增加 API 聚合对象或多格式兜底，不用 `any`、`@ts-ignore` 或断言掩盖契约错误。
- 设置串行 PATCH。`settings.pinnedTabs` 跨设备共享，只有字段缺失时才迁移本地旧值，`[]` 表示清空。远端固定不抢焦点，取消固定不关编辑页。
- 默认 `en`，另支持 `zh-CN`。`web/src/i18n.ts` 组合公共及页面词典，两种语言同步维护。后端按 `Accept-Language` 协商并返回 `Content-Language`。按状态和业务码判断错误，切换语言不改索引格式、用户正文或路径。代码高亮固定为 highlight.js Atom One Dark。
- 插件是同页面执行的受信任 JS，无沙箱隔离。SDK 见 `web/src/common/plugin-api/index.d.ts`，生命周期见 `web/src/common/plugins/`。写入走工作区适配器和 revision 检查，故障停用时保留原文。PWA 只缓存静态应用外壳和按需字体，不缓存私有 API、笔记、图片或插件，不提供离线笔记同步。

### 存储和资源限制

- Go 默认 `RAWMARK_ADDR=:8080`、`RAWMARK_DATA=/data`、`RAWMARK_VAULT=$RAWMARK_DATA/vault`。`rawmark.db` 保存实例状态，`index.db` 是可重建的 FTS5 索引。vault 保存正文、图片和 `.rawmark/` 元数据。同一数据集只运行一个实例。原生实例写入后不可直接启动旧数据副本。
- 用户路径必须相对 vault，拒绝隐藏段、越界和符号链接逃逸。删除笔记不直接清理共享图片。普通导入校验后发布，不覆盖已有目标或自动抓取远程链接。设置导入按资源合并，完整恢复替换实例数据，两者不可混用。
- 单篇笔记 20 MiB，图片 50 MiB，字体 30 MiB。插件 ZIP 上限 10 MiB，展开 20 MiB、128 项。笔记导入总量上限 100,000,000 字节，展开 512 MiB、10,000 项。维护归档上限 2 GiB，展开 8 GiB、100,000 项，按会话顺序分块，每块最多 8 MiB。
- 维护操作串行并排空普通 API。SQLite 快照用 `VACUUM INTO`，不可只复制运行中的主库文件。完整恢复先校验并生成回退备份，按 `prepared → applying → verifying` 推进，清会话、重建索引，监听成功后提交，失败回退。新实例和已迁移实例不重复运行历史迁移 SQL。
- `runtime/config/rawmark.env`、真实数据、vault、数据库、日志和备份按私有资源处理。开发、文档核查和测试不读取这些内容。恢复、迁移、回收站和清理测试只用隔离的合成数据。

## 开发与强制验证

从仓库根目录执行。`go.mod` 要求 Go 1.27.2 或更高版本，前端用 Node.js 24+、pnpm 12.11.2、TypeScript 6、Vite、Element Plus 和 Axios。保留 `web/pnpm-lock.yaml` 和 `web/pnpm-workspace.yaml` 的构建许可及 CodeMirror、Lezer 版本覆盖。打包和原生部署脚本使用 Python 3.11+ 的 `hashlib.file_digest`。

| 场景 | 命令和要求 |
| --- | --- |
| 依赖与开发 | `go mod download`、`pnpm -C web install --frozen-lockfile`。`./scripts/dev.sh` 会安装前端依赖并启动 Go 和 Vite，默认 `.dev-data`、`127.0.0.1:8080` 和 `5173`。先核实继承的 `RAWMARK_DATA`、`RAWMARK_VAULT`。`API_PORT` 控制后端及 `/api` 和 WebSocket 代理，`WEB_PORT` 控制 Vite，`--host` 开放局域网。 |
| 定向验证 | 例如 `go test ./internal/api -run TestOpenAPICoversRoutes`、`pnpm -C web exec vitest run src/http/axios.test.ts`。涉及编辑、保存、身份变化或恢复时，覆盖原文、未保存状态、冲突及失败回退。 |
| 完整检查 | `sh scripts/ci-check.sh development` 会安装锁定依赖并生成构建产物。`release` 模式另执行 `pnpm -C web build:demo` 生成 `web/dist-demo`。 |
| 本地打包 | 对应模式检查通过后，在含 Git 元数据的干净工作树执行 `CI_RUN_ID=1 sh scripts/ci-package.sh development`。数字为本地回执示例。写入 `package/`、`downloads/`，在 Linux amd64 运行合成数据冒烟。`release` 模式交叉编译 Linux、Windows、macOS 各 amd64 和 arm64，其余五个目标无原生运行验收。 |
| 纯文档 | 核对事实、路径、引用及 `git diff --check`，单独检查未跟踪文件的内容和空白。 |

代码改动按影响执行对应检查。完整顺序以 `scripts/ci-check.sh` 为准，保留以下覆盖范围。

1. `python3 -m unittest discover -s scripts/tests -v`。前端依次执行 `pnpm -C web lint:check`、`pnpm -C web typecheck`、`pnpm -C web test --maxWorkers=2`、`pnpm -C web build`。`lint` 会自动修复，检查用 `lint:check`。
2. `go vet -tags dev ./...`、`go test ./internal/...`、`go test -tags dev ./web ./cmd/rawmark`。开发页面由 Vite 提供，`web/embed_dev.go` 从磁盘读取静态目录。正式模式先生成 `web/dist` 供 `web/embed.go` 嵌入，再运行 `go vet ./...` 和 `go test ./web ./cmd/rawmark`。
3. `internal/vault` 和 `internal/watch` 的权限测试必须以非 root 运行。完整脚本在 root 下用 `setpriv` 切至 UID/GID 65534 并清空补充组。浏览器、race 和 Docker 冒烟按改动风险选用。

`web/vite.config.ts` 生成 `web/types/auto/*.d.ts`、构建指纹、PWA 文件和字体统计。修改源文件或配置后重新生成并核对差异。Maple Mono v7.9 已入库，常规构建不重新制备字体，维护入口为 `scripts/prepare-maple-font.py`。

## 运行和交付边界

- 以 root 运行 `./start.sh` 会通过 `scripts/native.py` 构建当前工作区快照，含未忽略的未跟踪文件。检查和冒烟通过才切换 `runtime/current` 与 `rawmark-dev.service`。`./stop.sh` 停服，`./status.sh` 只读。手动启停共用 `runtime/.deploy.lock`。unit 以 root 运行，须保留文件系统保护，禁止不可信用户写入脚本、配置、构建目录和 unit。`--systemd` 钩子不构建、不取部署锁、不递归调用 systemctl。
- 原生部署约定 `127.0.0.1:15000`。实际监听由私有环境配置决定，须与健康探测、前端指纹探测及反代一致。激活还须比对实际进程二进制摘要，失败恢复旧产物、unit 和服务状态。容器使用 distroless nonroot，`deploy/docker-compose.yml` 默认将容器 8080 发布到 `0.0.0.0:21000`。
- Gitea 是唯一上游，普通 push 不触发构建、发布、部署或同步。交付前核对目标可信 `main` 的 `.gitea/workflows/`、`scripts/manual-release.py` 和同版本部署指南。两个手动工作流只从可信 main 执行，共用 `rawmark-delivery`。正式发布、GitHub/GHCR 同步和部署各自独立，由操作者分别发起。远端写入结果不明时先核对任务和目标状态，不重复分派。
- 固定控制代码和来源完整 SHA，候选构建不得继承发布凭据。版本取提交 UTC 日期和 8 位 SHA。核验 Gitea Release、注解 TAG 及其目标、`build.json`、附件和双架构镜像，最后写入并读回 `release-complete.json`。已完成的同 SHA 版本复用原件。未完成版本先证明旧任务已结束和资源归属，保留正确 TAG，陌生内容、凭证冲突或写入结果不明时停止核对。CI 只按本次任务和尝试清理资源，不做全局 prune。
- GitHub 同步前核实 GitHub Actions 已关闭，不更改设置。只快进批准的分支，核对 TAG，复制验收过的六包、`SHA256SUMS`、`build.json` 和同摘要镜像，禁止强推、删除历史或重建原件。

## 接续

根目录 `MEMORY.md` 是唯一项目记忆。主代理在可独立接续的阶段完成、关键决策改变或遇到重要阻塞时原位更新。区分工作区、Git 缓存引用、历史远端验收和实际运行状态，写明验证适用版本及尚未完成的步骤。历史操作不延续授权。
