# dingtalk-live-replay-downloader

[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-userscript-blue)](https://www.tampermonkey.net/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Changelog](https://img.shields.io/badge/CHANGELOG-4.0.0-informational)](CHANGELOG.md)

在浏览器内下载钉钉直播**回放**：通过公开接口获取带签名的 m3u8 播放列表，下载全部切片并合并为一个文件. **无需登录钉钉账号**，打开回放页即可使用.

> 仅用于下载你有权留存的内容.

**中文（默认）** ｜ [English](#english-version)

---

## 功能

**核心**

- **免登录**：`GET /csrf` + `POST /getOpenLiveInfoV2` 获取带签名的播放地址，全程匿名.
- **MP4（默认）/ TS**：MP4 由 `mux.js` 在浏览器内转封装，已修正时长与进度条；TS 为原始切片直接拼接，兼容性最好.
- **分辨率**：自动识别多码率档位（默认选最高带宽）；单档 TS 会探测原始分辨率（如 `1280×720`）；支持自定义 `宽x高` 并匹配最接近的真实档位.
- **下载队列**：每行一个回放，支持完整链接、裸查询串、`roomId liveUuid` 等写法；顺序执行，单项失败不中断整队.
- **断点续传与校验**：切片缓存存入 IndexedDB，刷新或关页后可续传；完成后逐片校验数量、非空与 TS 同步字节，异常片置空并保留好片，支持「只重试失败切片」.
- **截取**：默认按切片边界对齐（约 30 秒粒度）；可选帧级精确截取（对齐关键帧，需先下载完整回放，仅支持 TS）.
- **调度与预下载**：默认开启智能调度（大切片优先 + 自适应并发）和解析后后台预下载（仅存内存，不落盘）.
- **下载控制**：暂停/继续、中断、删除已下载；下载前预估体积，下载中显示速度与预计剩余时间.

**导出**

- 面板底部统一为「下拉 + 导出」：诊断日志（`.txt`）、m3u8 播放列表（`.m3u8`）、聊天记录（`.txt` / `.json` / `.csv` / `.html`），选择会记住.
- 诊断日志包含版本、解析结果、设置与页面异常，并自动抹除播放地址中的签名参数.

**面板**

- 可拖拽并记住位置；可收起为右下角横条，解析阶段进度条为蓝色、下载阶段为绿色.
- **内嵌侧栏（实验性，默认关）**：页面加载时挂到右侧「互动/简介」页签下方，顶边把手可调高度；侧栏消失时自动回到悬浮.
- **下载光环**：下载时面板边缘显示流动渐变光带；4K / 高 DPI 屏可开启「光环性能模式」关闭辉光与流动动画.
- 毛玻璃效果（默认关）、深色主题、完成/失败系统通知与提示音（默认关）.
- 快捷键：`空格` 开始/暂停，`Esc` 中断或收起/展开，`M` 收起.
- 自动检查更新（默认开），更新源可选 Gitee（默认）/ GitHub / 自动.

**aria2（实验性，默认关）**

- 开启后所有下载任务改为逐条 `addUri` 推送到本机 aria2，跳过浏览器内下载、拼接与保存；AES-128 与 fMP4 会明确拒绝.
- 可配置主机、端口、密钥、保存目录并「测试连接」；只连 `127.0.0.1`.

**协议**

- 支持多码率、AES-128、fMP4 / BYTERANGE.
- 并发 1–16（默认按 CPU 逻辑核数 ×2 自动识别），重试 1–10（默认 3，指数退避）.

---

## 安装

1. 安装 [Tampermonkey](https://www.tampermonkey.net/).
2. 打开 Raw 地址触发安装（GitHub 或 Gitee 镜像二选一）：

   ```
   https://raw.githubusercontent.com/Vectg/dingtalk-live-replay-downloader/main/%E9%92%89%E9%92%89%E7%9B%B4%E6%92%AD%E5%9B%9E%E6%94%BE%E4%B8%8B%E8%BD%BD.user.js
   ```

   国内访问慢可用 Gitee 镜像：

   ```
   https://gitee.com/Vectg/dingtalk-live-replay-downloader/raw/main/%E9%92%89%E9%92%89%E7%9B%B4%E6%92%AD%E5%9B%9E%E6%94%BE%E4%B8%8B%E8%BD%BD.user.js
   ```

   脚本带 `@updateURL` / `@downloadURL`，装过后可在 Tampermonkey 或面板底部「检查更新」升级.

3. Edge / Chrome 还需打开 `edge://extensions/`（或 `chrome://extensions/`）→ 篡改猴 → 详细信息 → 开启 **「允许用户脚本」**.

> 面板不出现时：确认「允许用户脚本」已开 → 脚本已启用 → `Ctrl+F5` 强制刷新 → 查看 F12 Console.

---

## 使用

1. 打开回放页（`n.dingtalk.com/dingding/live-room/index.html?roomId=...&liveUuid=...`），右下角出现面板并自动读取链接.
2. 按需设置文件名、输出格式与截取时长；并发、重试等选项在「更多设置」.
3. 解析完成后后台预下载切片，点「下载本页回放」即可合并保存.
4. 完成后状态栏显示 `✅ 完成`，文件存入浏览器默认下载目录.
5. 也可粘贴任意回放链接后直接下载；点「收起」可缩成横条.

`.ts` 可用 ffmpeg 重封装：

```bash
ffmpeg -i in.ts -c copy -bsf:a aac_adtstoasc out.mp4
```

---

## 原理

- `GET https://lv.dingtalk.com/csrf`：不能带 `Origin` 头（否则 403），返回 token 并种下 `XSRF-TOKEN` cookie.
- `POST https://lv.dingtalk.com/getOpenLiveInfoV2`：body 为单个对象 `{roomId, liveUuid}`，同时带 cookie 与 `X-XSRF-TOKEN` 头，返回 `openLiveDetailModel.playbackUrl`（带签名 m3u8，约 10 天有效）.
- 解析 m3u8 得到各带签名的切片 URL，并发下载后按顺序拼接.
- V1 接口对匿名用户返回空 `playbackUrl`；`sliceCount` / `sliceDuration` 是雪碧图参数，不是切片数，以 m3u8 实际条目为准.
- **MP4 时长修补**：`mux.js` 把 `mvhd/tkhd/mdhd` 的 duration 写成 `0xFFFFFFFF`；脚本按 `tfdt + Σtrun` 计算真实时长并写回，媒体数据与文件大小不变.

---

## 开发

```bash
git clone https://github.com/Vectg/dingtalk-live-replay-downloader.git
cd dingtalk-live-replay-downloader
node test/run.js
```

`test/extract.js` 直接从已发布的 `钉钉直播回放下载.user.js` 抽取函数执行，测试对象就是用户实际安装的脚本.

CI 在每次 push / PR 上运行 `node --check`、`node test/run.js` 与 `test/version_guard.sh`（修改脚本但未提升 `@version` 时失败）.

---

## 已知限制

- 截取默认按切片边界对齐（约 30 秒）；帧级精确截取需先下载完整回放，且仅支持 TS（fMP4 自动退回切片对齐）.
- MP4 转封装需运行时从 jsDelivr 加载 `mux.js`；网络不通或被页面 CSP 拦截时请改用 TS.
- 下载光环在 4K / 高 DPI 屏上可能不够顺滑，可开启「光环性能模式」.
- 回放签名约 10 天有效，过期后重新下载即可.
- 已授权 `@connect *`（HLS CDN 域名随回放变化）；介意可改为具体域名.
- 权限仅限 `GM_xmlhttpRequest`、`GM_download`、`GM_addStyle`、`GM_getValue` / `GM_setValue`、`GM_notification`；脚本只读取当前页 URL 的查询参数，不读取、不上传页面内容.

---

## 版权提示

脚本通过钉钉公开接口获取回放播放地址，不破解也不篡改签名. 钉钉《用户协议》可能对自动化访问有专门条款，回放内容亦可能受版权保护. 请仅下载**你有权留存**的内容，不要传播或用于商业用途.

---

## English version

<details>
<summary><b>Click to expand the English version</b> — click to collapse</summary>

A Tampermonkey userscript that downloads publicly accessible DingTalk live replays **without logging in**: it obtains a signed m3u8 playlist through public APIs, downloads every segment in the browser and merges them into one file.

> Only download content **you have the right to keep**.

---

## Features

**Core**

- **No login**: `GET /csrf` + `POST /getOpenLiveInfoV2` return a signed playback URL; fully anonymous.
- **MP4 (default) / TS**: MP4 is remuxed in-browser with `mux.js`, with duration and seeking fixed; TS is a raw segment concatenation with the widest compatibility.
- **Resolution**: multi-variant playlists are detected automatically (highest bandwidth by default); single-variant TS streams get their original resolution probed (e.g. `1280×720`); custom `width x height` is matched to the closest real variant.
- **Queue**: one replay per line (full URL, bare query string, `roomId liveUuid`, etc.); runs sequentially and a single failure does not abort the queue.
- **Resume and integrity check**: segments are cached in IndexedDB across reloads; on completion each segment is checked for count, non-empty data and TS sync-byte alignment; bad segments are nulled while good ones stay cached, and 「只重试失败切片」 retries only the failures.
- **Clipping**: slice-boundary alignment by default (about 30s); optional frame-accurate clipping snaps to keyframes (downloads the full replay first; TS only).
- **Scheduling and pre-download**: smart scheduling (largest segments first + adaptive concurrency) and background pre-download after parsing (memory only) are on by default.
- **Controls**: pause/resume, interrupt, delete downloaded; size estimate before download and live speed / ETA while downloading.

**Export**

- One dropdown + 「导出」 button exports the diagnostic log (`.txt`), the m3u8 playlist (`.m3u8`) or chat history (`.txt` / `.json` / `.csv` / `.html`); the choice is remembered.
- The diagnostic log includes version, parse results, settings and page errors, and strips signature parameters from playback URLs.

**Panel**

- Draggable with remembered position; collapses to a bar at the bottom-right (blue while parsing, green while downloading).
- **Dock into the side column (experimental, off by default)**: mounts under the 互动/简介 tabs on page load; the top grip resizes it; falls back to floating if the column disappears.
- **Download halo**: a flowing gradient band wraps the panel while downloading; 光环性能模式 (4K / high-DPI) drops the glow filter and flowing animation.
- Frosted glass (off by default), dark theme, completion/failure notifications and sounds (off by default).
- Shortcuts: `Space` start/pause, `Esc` interrupt or collapse/expand, `M` collapse.
- Automatic update check (on by default); update source: Gitee (default) / GitHub / Auto.

**aria2 (experimental, off by default)**

- When on, every download is handed to local aria2 via `addUri`; in-browser download, concatenation and saving are skipped. AES-128 and fMP4 are rejected with a clear reason.
- Configurable host, port, secret and save directory, plus 「测试连接」; connects to `127.0.0.1` only.

**Protocol**

- Multi-bitrate, AES-128, fMP4 / BYTERANGE.
- Concurrency 1–16 (auto-detected as CPU logical cores × 2 by default); retries 1–10 (default 3, exponential backoff).

---

## Installation

1. Install [Tampermonkey](https://www.tampermonkey.net/).
2. Open either Raw URL to install (GitHub or Gitee mirror):

   ```
   https://raw.githubusercontent.com/Vectg/dingtalk-live-replay-downloader/main/%E9%92%89%E9%92%89%E7%9B%B4%E6%92%AD%E5%9B%9E%E6%94%BE%E4%B8%8B%E8%BD%BD.user.js
   ```

   Gitee mirror:

   ```
   https://gitee.com/Vectg/dingtalk-live-replay-downloader/raw/main/%E9%92%89%E9%92%89%E7%9B%B4%E6%92%AD%E5%9B%9E%E6%94%BE%E4%B8%8B%E8%BD%BD.user.js
   ```

   `@updateURL` / `@downloadURL` are included, so once installed it can upgrade through Tampermonkey or the panel's 「检查更新」.

3. On Edge / Chrome, also open `edge://extensions/` (or `chrome://extensions/`) → Tampermonkey → Details → enable **"Allow user scripts"**.

> If no panel appears: confirm "Allow user scripts" is on → the script is enabled → hard-reload with `Ctrl+F5` → check the F12 console.

---

## Usage

1. Open a replay page (`n.dingtalk.com/dingding/live-room/index.html?roomId=...&liveUuid=...`); the panel appears at the bottom-right and reads the link automatically.
2. Optionally set filename, output format and clip range; concurrency, retries and other options live in 更多设置.
3. After parsing, segments are pre-downloaded in the background; press 「下载本页回放」 to merge and save.
4. On completion the status line shows `✅ 完成` and the file is saved to the browser's default download folder.
5. You can also paste any replay link and download without staying on that page; 「收起」 shrinks the panel to a bar.

To remux a `.ts` with ffmpeg:

```bash
ffmpeg -i in.ts -c copy -bsf:a aac_adtstoasc out.mp4
```

---

## How it works

- `GET https://lv.dingtalk.com/csrf`: must not send an `Origin` header (403 otherwise); returns a token and sets the `XSRF-TOKEN` cookie.
- `POST https://lv.dingtalk.com/getOpenLiveInfoV2`: single-object body `{roomId, liveUuid}`, with both the cookie and the `X-XSRF-TOKEN` header; returns `openLiveDetailModel.playbackUrl` (signed m3u8, valid for about 10 days).
- The m3u8 is parsed into individually signed segment URLs, downloaded concurrently and concatenated in order.
- The V1 endpoint returns an empty `playbackUrl` for anonymous callers; `sliceCount` / `sliceDuration` are sprite-sheet parameters, not segment counts.
- **MP4 duration repair**: `mux.js` writes `0xFFFFFFFF` into `mvhd/tkhd/mdhd`; the script computes the real duration from `tfdt + Σtrun` and writes it back. Media data and file size are unchanged.

---

## Development

```bash
git clone https://github.com/Vectg/dingtalk-live-replay-downloader.git
cd dingtalk-live-replay-downloader
node test/run.js
```

`test/extract.js` extracts functions directly from the shipped `钉钉直播回放下载.user.js`, so tests run against exactly what users install.

CI runs `node --check`, `node test/run.js` and `test/version_guard.sh` (fails if the script changes without a `@version` bump) on every push / PR.

---

## Known limitations

- Clipping aligns to slice boundaries by default (about 30s); frame-accurate clipping downloads the full replay first and works for TS only (fMP4 falls back to slice alignment).
- MP4 remuxing loads `mux.js` from jsDelivr at runtime; use TS if the CDN is unreachable or blocked by page CSP.
- The download halo may look choppy on 4K / high-DPI displays; enable 光环性能模式.
- Replay signatures last about 10 days; press download again after they expire.
- `@connect *` is granted because HLS CDN hosts vary per replay; replace it with explicit hosts if you prefer.
- Permissions are limited to `GM_xmlhttpRequest`, `GM_download`, `GM_addStyle`, `GM_getValue` / `GM_setValue` and `GM_notification`. The script only reads the current page URL's query parameters; it neither reads nor uploads page content.

---

## Copyright

The script obtains replay playback URLs through DingTalk's public interfaces and neither cracks nor modifies their signatures. DingTalk's Terms of Service may restrict automated access, and replay content may be copyrighted. Download only content **you have the right to keep**; do not redistribute or use it commercially.

---

</details>

---

## License / 许可

[MIT](LICENSE)
