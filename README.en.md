# dingtalk-live-replay-downloader

[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-userscript-blue)](https://www.tampermonkey.net/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Changelog](https://img.shields.io/badge/CHANGELOG-4.1.1-informational)](CHANGELOG.md)

A Tampermonkey userscript that downloads publicly accessible DingTalk live replays **without logging in**: it obtains a signed m3u8 playlist through public APIs, downloads every segment in the browser and merges them into one file.

> Only download content **you have the right to keep**.

[中文](README.md) ｜ **English**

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
- Logs and the status line use plain-text tags such as `[ok]` / `[err]` / `[warn]` / `[info]`, with `> ` as the status-line prompt.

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
4. On completion the status line shows `[ok] 完成` and the file is saved to the browser's default download folder.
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

## License

[MIT](LICENSE)
