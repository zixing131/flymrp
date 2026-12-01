# EdgeOne Blob 与小体积部署包

目标项目 `flymrp`（`makers-gciglthrse9a`），域名 `flymrp-bgoitpfz.edgeone.cool`，命名空间 `my-store`。工作目录 `/Users/zixing/Documents/zixing/github/flymrp`。

## 2026-12-01 更新包

当前部署包为 `artifacts/edgeone/flymrp-edgeone.zip`，**513244 字节、42 个文件**。包含当前主线的显示、音频、系统组件更新，以及 `mr_table[19]` 的三参数 `strtoul` 修复。打包记录见 [edgeone-package-2026-12-01.json](edgeone-package-2026-12-01.json)。

932 项测试通过、2 项跳过，类型检查通过。ZIP CRC、部署目录及前端构建字节一致性、包内网络配置 GET/HEAD 均已校验；使用现有上传记录验证运行资源，本轮未上传、部署或推送远程。下方 2026-10-29 数据保留为历史记录。

## 直接上传的文件

使用 `artifacts/edgeone/flymrp-edgeone.zip`，不要压缩完整 `dist` 上传。2026-10-29 更新包为 **280594 字节**，包含 35 个文件，根目录直接包含 `index.html` 和 `edge-functions/`。其内容仅包括网页、前端脚本、PWA 图标、许可证、必要配置和已打包的函数。最新本地打包记录见 [edgeone-package-2026-10-29.json](edgeone-package-2026-10-29.json)。

本轮包含兼容性修复、合辑下载适配和资源 ZIP 安装。资源总索引从现有资源重建，SHA-256 与此前已上传的版本完全相同，没有将空索引上传覆盖现网资源。网络配置由 Blob 函数内置当前 `assets/network-rules.json`，与播放器保持一致，无需修改云端历史配置对象。已验证 ZIP CRC、文件与构建的一致性，以及包内配置的 GET/HEAD 和旧 URL 跳转；本轮没有上传或部署。

官方说明：[直接上传](https://pages.edgeone.ai/document/direct-upload)。直接上传不会执行 `npm install`，因此打包器使用 esbuild 将 Blob SDK 和分片清单全部并入函数，检查没有未解析的模块导入。保留 SDK 的平台部署凭据占位符与环境回退；用户 API token 不进入 ZIP。正式生产部署尚未执行，包内函数已通过本地部署环境模拟及实际 Blob 读取验证。

## 已迁入 Blob 的数据

- 2640 个商店 MRP、1286 个不同图标，保持 `mrp-files/`、`mrp-icon/` 路径。
- 12 个商店资源 ZIP。
- 完整构建中的 **16509 个运行资源文件**，使用 `runtime/` 前缀，包括 `mythroad_res`、字体、系统组件、游戏索引和配置。先前单独上传的 73 个大文件也包含在这 16509 项中。
- 18 个超过 2000000 字节的文件保留分片协议：33 个去重分片，每片最多 1900000 字节。

15 条目录或文件级改写规则，将原静态资源 URL 转到同域 `/blob/runtime/`。游戏和资源索引也在 Blob，PWA 请求地址保持有效。游戏数据不在部署 ZIP 内。

原始 `dist/` 保留完整静态构建；`artifacts/edgeone/deploy/` 是小体积部署目录。打包器验证每个迁出的文件与上传日志中的 SHA-256 一致，拒绝未上传、内容已变化或缺少已验证分片的文件。唯一内置配置 `network-rules.json` 则要求本地构建与源码文件一致，`/blob/runtime/network-rules.json` 和旧资源 URL 均由新函数返回；验证器按 JSON 内容比较该配置，其余资源仍逐字节校验。

## 上传、编译与打包

API token 仅通过环境变量或仓库外私有文件读取。首次上传完整商店、图标和商店资源：

```sh
EDGEONE_TOKEN_FILE=/path/to/private-token npm run upload:edgeone -- --resources
```

完整构建仍写入 `dist/`，用于上传运行时资源；EdgeOne 壳构建单独写入 `dist-edgeone/`，用于部署。两者都完成后，再更新运行时资源、生成分片和 ZIP：

```sh
MRP_GAME_DIR=./mrpfile MRP_RESOURCE_DIR=/path/to/mythroad_res npm run build
npm run build:edgeone
EDGEONE_TOKEN_FILE=/path/to/private-token npm run upload:edgeone:runtime
EDGEONE_TOKEN_FILE=/path/to/private-token npm run chunk:edgeone
npm run prepare:edgeone
EDGEONE_TOKEN_FILE=/path/to/private-token \
EDGEONE_FUNCTION_PATH='artifacts/edgeone/deploy/edge-functions/blob/[[path]].js' \
npm run verify:edgeone
```

`prepare:edgeone` 自动生成 ZIP，并强制要求大小小于 **25000000 字节**。先在临时目录完成产物，再替换部署目录，避免中途失败损坏上一份部署包。普通构建仍使用原商店来源；`build:edgeone` 使用同域 `/blob`。

## 验证证据

- `artifacts/edgeone/uploaded.jsonl`：逐对象字节数、SHA-256、强一致性回读时间。
- `runtime-summary.json`：16509 项已完成、缺失 0、失败 0。首轮 25 项回读未通过，重试后均通过，没有把它们跳过。
- `chunks-verified.jsonl`：分片上传校验。
- `zip-verification.json`：ZIP CRC、文件内容及 16509 条资源路径覆盖验证，凭据泄漏 0。
- `packaged-download-verification.json`：使用 ZIP 内同一打包函数和实际云端数据，通过实际生成的兼容路由函数返回 307，再访问 Blob 函数，不再模拟平台改写；验证 18 个分片文件及 6 个索引/组件的完整字节和 SHA-256，最大响应 1900000 字节。
- `package-summary.json`：ZIP 路径、大小和规则数。

本次相关 15 项测试及 TypeScript 检查通过。图标中部分文件虽然名为 `.png`，实际为 BMP；保持原始字节并返回真实 Content-Type。下载器支持失败重试、每片及合并文件的长度/MD5 校验；上传与独立下载验证额外使用 SHA-256。

详情汇总见 `docs/edgeone-upload-report.json`。本轮仅上传资源、准备部署包，未更新生产网站。

## 2026-09-14 生产资源 404 修复

生产站 `/system/gb16.uc2` 和 `/games/index.json` 返回平台 404，但 `/blob/runtime/system/gb16.uc2`、`/blob/api/list.json.gz` 正常；已上传资源存在，当前部署未应用预期改写规则。

EdgeOne 构建现在直接从 `/blob/runtime/` 加载字体、游戏索引、组件和资源文件，Worker 同步加载也使用这个前缀；PWA 预缓存同步调整。部署包同时生成 15 个独立兼容路由函数，将旧路径 307 跳转到 Blob，不再仅依赖 edgeone.json。普通静态构建保持原有路径。

线上字体通过实际分片下载器合并后为 2097152 字节，SHA-256 为 `6a6d819025765b4b967aa9dd5c7efc5c86b06265b73a14db91869b22bf3d2dd5`，与原文件一致。新版包需重新上传部署后，浏览器才会使用这些修复；本次没有更新生产部署。

商店中已下载游戏的详情恢复显示尺寸、缩放、音乐播放器、屏幕旋转、运行倍速及键盘位置六项独立设置。设置自动保存，使用与启动器相同的游戏路径键，支持恢复默认，未覆盖的选项继续继承全局设置。
