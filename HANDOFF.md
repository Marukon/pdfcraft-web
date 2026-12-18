# PdfCraft Web 交接文档

## 1. 仓库来源与基线
- **上游项目**：`storytold/pdfcraft`（基线版本 `v0.23.2`，来源包 `pdfcraft-web-0.23.2.zip`）
- **目标仓库**：`https://github.com/Marukon/pdfcraft-web`（分支：`main`）
- **站点性质**：纯静态 WebAssembly 应用（Rust + egui + wgpu），无后端服务依赖。

## 2. 相对上游发布包的全部改动

### 2.1 主 Wasm 分片与去 Git LFS（适配 25 MB 单文件上限）
- 原包中的 `pdfcraft-web-4f567adfec4b02d7_bg.wasm` 大小为 `116,594,438` 字节（约 111.19 MiB），超过 GitHub 常规推送上限（100 MiB）与常见静态托管平台单文件上限（25 MiB）。
- 已按 `20,971,520` 字节（20 MiB）切分为 6 个分片，保留 `.wasm` 扩展名以继续匹配 `_headers` 与 `.htaccess` 的 MIME 和缓存规则：
  - `pdfcraft-web-4f567adfec4b02d7_bg.part00.wasm` ～ `part04.wasm`：各 `20,971,520` 字节
  - `pdfcraft-web-4f567adfec4b02d7_bg.part05.wasm`：`11,736,838` 字节
- 仓库已移除 `.gitattributes` 并卸载本地 `git-lfs` 钩子；所有文件（包括 `3,394,214` 字节的 `pdfcraft-ocr-worker-d9a7ea5f70977e3a_bg.wasm`）均以普通 Git 对象保存，仓内最大单文件为 `20,971,520` 字节。
- `index.html` 中做了对应调整：
  - 将原主 Wasm 的 `<link rel="preload">` 替换为 6 个分片的 `<link rel="preload" ... as="fetch" type="application/wasm" crossorigin="anonymous">`。
  - 在 `<script type="module">` 中使用 `Promise.all` 并行 `fetch` 6 个分片，逐片校验 `byteLength` 后写入 `Uint8Array(116594438)`，再通过 `init({ module_or_path: wasmBytes })` 初始化。
  - 保留 `pdfcraft-web-4f567adfec4b02d7.js` 与 `snippets/eframe-d31a8450ea12dfc1/inline0.js` 原样未改，维持 `index.html` 中的 SRI `integrity` 校验有效。

### 2.2 隐藏首页「加入 ArtCraft 社区」与顶栏右上角 Discord 按钮
- 上游 `v0.23.2` 发布于 `2026-12-02`，早于内置 `?embedded` 参数的 PR `#2490`（`2026-12-04` 合入上游 `main`），因此 `v0.23.2` Wasm 本身不支持 `?embedded` 开关。
- 为在不重新搭建 Rust/Trunk 编译链的前提下实现隐藏，对 `v0.23.2` Wasm 二进制做了两处等长指令修补（合入总字节数不变，改动落在 `pdfcraft-web-4f567adfec4b02d7_bg.part02.wasm`）：
  1. **跳过首页社区卡片**（`home::show`，函数 `fn[5273]` 偏移 `+0x061a`）：将 `45 0d 01`（`i32.eqz; br_if 1`）替换为 `1a 0c 01`（`drop; br 1`），跳过 `if community_card` 区块绘制并直接进入「推荐工具」。
  2. **跳过顶栏 Discord 按钮**（`chrome::title_bar` 尾部闭包，函数 `fn[8829]` 偏移 `+0x0032..+0x0038` 与 `+0x003b..+0x02ec`）：跳过 `Button::command("help.discord")` 绘制逻辑，保留其后的快捷键帮助、主题切换与偏好设置图标。

### 2.3 EdgeOne Pages 配置与页面图标
- 根目录新增 `edgeone.json`（333 行），配置安全响应头（`X-Robots-Tag`、`X-Content-Type-Options`、`Referrer-Policy`、`X-Frame-Options`）以及 HTML/JS/Wasm/媒体资源的 `Cache-Control` 与 `caches` TTL 策略。
- `index.html` `<head>` 添加 `<link rel="icon" href="data:," />`，避免浏览器默认请求 `/favicon.ico` 产生 404。

## 3. 关键文件清单
| 文件 | 说明 |
|---|---|
| `index.html` | 分片预加载、并行拉取拼接初始化、`data:,` icon 声明 |
| `pdfcraft-web-4f567adfec4b02d7_bg.part00.wasm` ～ `part05.wasm` | 主应用 Wasm 分片（其中 `part02.wasm` 含上述两处 UI 隐藏修补） |
| `pdfcraft-web-4f567adfec4b02d7.js` | wasm-bindgen 胶水脚本（原样保留） |
| `pdfcraft-ocr-worker-d9a7ea5f70977e3a*` | OCR Worker 脚本与 Wasm（3.24 MiB，未分片） |
| `models/` | 本地 OCR ONNX 模型及许可证 |
| `edgeone.json` | EdgeOne Pages 响应头与缓存配置 |
| `HOSTING.md` / `_headers` / `.htaccess` | 上游托管说明与参考配置（原样保留） |

## 4. 升级与维护注意事项
1. **升级新版本**：若后续从上游更新 `pdfcraft-web-<new>.zip`，需要重新切分主 `.wasm` 并更新 `index.html` 中的分片文件名、片数与预期字节数。若新版已包含 `#2490`（`?embedded`），可通过在 `index.html` 调用 `init(...)` 前补全 `embedded=1` 查询参数来隐藏社区与 Discord 入口，无需沿用针对 `v0.23.2` 固定函数偏移的二进制补丁。
2. **SRI 完整性**：`index.html` 对 `pdfcraft-web-4f567adfec4b02d7.js` 与 `snippets/eframe-d31a8450ea12dfc1/inline0.js` 配置了 `integrity` 属性；若修改这两份 JS 文件，必须同步更新或移除对应 `integrity`。
3. **部署要求**：静态服务器需为 `.wasm` 返回 `application/wasm` MIME 类型，并建议保持 `Cross-Origin-Opener-Policy: same-origin`（参见 `HOSTING.md`）。

## 5. 验证记录
- **Wasm 完整性**：修补与拼接后经 Node.js `v26.15.1` 的 `WebAssembly.validate` 与 `WebAssembly.compile` 验证通过，总字节数为 `116,594,438`。
- **单文件体积**：仓内所有追踪文件均小于 25 MB（最大为 `20,971,520` 字节）。
- **本地浏览器实测**：通过本地 HTTP 服务访问，所有 15 个资源请求均返回 HTTP 200，无控制台报错；首页「加入 ArtCraft 社区」卡片与顶栏右上角 Discord 按钮均未显示，其余界面与工具栏正常渲染。
