# Changelog

本仓库版本采用语义化版本（SemVer）。格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

## [Unreleased]

### Changed

- 兼容基线升级到 `@deepseek-ai/dsh 0.4.0-rc.2`（2026-12-30）：在 `/tmp/dshchk` 安装该版本后跑 `npm test`，35 项全过（含真实 `WebServer` 集成，未跳过）；无需改动 `host.js`。该版 DSH 要求 Node `^24.22.3 || >=26.13.1`，验证使用 Node 24.24.0。
- 兼容基线升级到 `@deepseek-ai/dsh 0.4.0-rc.1`（2026-12-28）：在 `/tmp/dshchk` 安装该版本后跑 `npm test`，35 项全过（含真实 `WebServer` 集成，未跳过）；无需改动 `host.js`。该版 DSH 要求 Node `^24.22.3 || >=26.13.1`，验证使用 Node 24.24.0。
- 兼容基线升级到 `@deepseek-ai/dsh 0.3.0-rc.5`（2026-12-27）：在 `/tmp/dshchk` 安装该版本后跑 `npm test`，35 项全过（含真实 `WebServer` 集成，未跳过）；无需改动 `host.js`。
- 兼容基线升级到 `@deepseek-ai/dsh 0.3.0-rc.4`（2026-12-19）：在 `/tmp/dshchk` 安装该版本后跑 `npm test`，35 项全过（含真实 `WebServer` 集成，未跳过）；无需改动 `host.js`。
- 兼容基线升级到 `@deepseek-ai/dsh 0.3.0-rc.3`（2026-12-17）：在 `/tmp/dshchk` 安装该版本后跑 `npm test`，35 项全过（含真实 `WebServer` 集成，未跳过）；无需改动 `host.js`。

## [2.1.0] - 2026-12-15

### Changed

- 兼容基线升级到 `@deepseek-ai/dsh 0.3.0-rc.2`（2026-12-15）：在 `/tmp/dshchk` 安装该版本后跑 `npm test`，35 项全过（含真实 `WebServer` 集成，未跳过）；保留 0.2.x 路径。
- 适配 DSH 0.3.x 的 `webServer` 变更：`registerFallback` 会把函数规整成 `{ handler }` 对象，路由与 fallback 新增 `auth`，handler 新增第三个参数 `peer`。现在支持函数式 / `{ handler }` / `{ resource }` fallback，包装时原样保留 `auth` 等字段，并透传 `peer`。
- 兼容基线升级到 `@deepseek-ai/dsh 0.2.2-rc.5`（2026-11-20）：在 `/tmp/dshchk` 安装该版本后跑 `npm test`，32 项全过（含真实 `WebServer` 集成，未跳过）；无需改动 `host.js`。

### Fixed

- **CI 的真实 WebServer 集成不再被静默跳过**：npm 本地安装会把 `@deepseek-ai/*` 提升到 `<prefix>/node_modules`，工作流此前却把 `DSH_NODE_MODULES` 指向不存在的 `.../@deepseek-ai/dsh/node_modules`，Linux runner 上集成测试直接 `skip`，兼容检查实际只跑了 mock。现在指向正确目录，且显式设置但解析失败时直接报错，不再回退跳过。
- `DSH_NODE_MODULES` 同时兼容提升后的 `<prefix>/node_modules` 与旧写法的 `.../@deepseek-ai/dsh/node_modules`。

## [2.0.0] - 2026-11-09

### Fixed

- **兼容 DSH 0.2.x 的双路由模型**：`webServer` 现在既有 handler 路由也有 resource 路由，SPA 的 fallback 席位也从裸 handler 变成 `{ resource }`。v1.0.x 只认 `route.handler` / function fallback，把 `{ resource }` 当函数调用，导致 DSH 0.2.2 升级后**每个请求都返回 400**。v2 按形态分别包装，并保持注册形态不变。
- **修复 handler 包装的状态码 bug**：handler 直接写 `res.statusCode`（而非 `writeHead`）时，204 / 304 会被改写成 200；现在以真实状态码为准。
- **修复 `flushHeaders` 语义**：调用 `flushHeaders()` 视为流式响应，立即把已缓冲的头部与字节透传出去（v1 会吞掉 flush，影响长连接/下载）。

### Added

- **resource 路由流式压缩**：对 Fetch `Response` 用 `CompressionStream("gzip")` 边读边压，不再整体缓冲；只对真实 HTTP 交换生效，`readResource` 的进程内读取保持原始字节。
- **与 DSH 内置 gzip 共存**：检测到 `webServer.config.compression === "gzip"`（DSH 0.2.0 起的内置 listener 级中间件）时自动让位，不重复编码、不缓冲，只记一条日志。
- 测试从 19 项扩到 31 项，新增 resource 路由、`{resource}` fallback、`readResource`、内置 gzip 让位、状态码等用例。

### Changed

- `version` 导出与 `package.json` 同步为 2.0.0；`npm test` 直接跑测试。

## [1.0.0] - 2026-08-15

### Added

- 首个稳定版本：透明 gzip 压缩中间件（宿主侧，`webServer` seam）。
- 包装已注册的 exact / prefix 路由与 fallback，并接管 `register` / `registerFallback`，后续注册的路由自动生效。
- 透传白名单：HEAD / Range、SSE、已编码响应、zip / octet-stream / 图片 / 音视频 / 字体 / wasm、小于 512 字节、204 / 304。
- 正确 HTTP 语义：移除 `content-length`、添加 `content-encoding: gzip`、合并 `vary: accept-encoding`；非 gzip 客户端响应逐字节不变。
- 完整生命周期：disposer 还原全部包装，禁用/卸载无残留。
- 测试套件：`test/gzip.test.mjs`（node:test，19 项断言）+ `test/smoke.sh`。
- 实测基准：`docs/benchmark.md`（session.history 单页 12.6 MB → 1.06 MB，8.4%）。
