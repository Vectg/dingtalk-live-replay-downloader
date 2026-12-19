# dingtalk-live-replay-downloader

[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-userscript-blue)](https://www.tampermonkey.net/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Changelog](https://img.shields.io/badge/CHANGELOG-4.3.0-informational)](CHANGELOG.md)

Download DingTalk live replays in the browser without logging in. Open a replay page and save it as MP4 or TS.

> Only download content **you have the right to keep**.

[中文](README.md) ｜ **English**

---

## Features

- **No login**: works on any replay page anonymously.
- **MP4 / TS**: MP4 by default, or raw TS.
- **Resolution**: highest quality automatically; switch variants on multi-bitrate replays.
- **Queue**: one replay per line, processed sequentially; one failure does not stop the rest.
- **Standalone batch page**: open it from the panel's 批量下载 link or the Tampermonkey menu, paste multiple links and download sequentially; save as separate files or a zip (over 512 MB falls back to separate files).
- **Resume**: continue after reload or closing the page; integrity check on completion and retry failed segments only.
- **Clipping**: clip by time; optional frame-accurate clipping (experimental, TS only).
- **Smart scheduling & pre-download**: adaptive concurrency and background segment caching.
- **Controls**: pause/resume, cancel, delete cached data; live speed, size and ETA.
- **Panel**: draggable and collapsible; optional docked sidebar, frosted glass, dark theme.
- **Export**: diagnostic log, m3u8 playlist and chat history (txt / json / csv / html).
- **aria2 (experimental, off by default)**: hand downloads to local aria2.
- **Notifications**: system notification and sound on completion/failure (off by default).

---

## Installation

1. Install [Tampermonkey](https://www.tampermonkey.net/).
2. Pick a channel and open its Raw URL to install (switch later in 更多设置 → 更新渠道):

   **Stable (recommended)**

   ```
   https://raw.githubusercontent.com/Vectg/dingtalk-live-replay-downloader/stable/%E9%92%89%E9%92%89%E7%9B%B4%E6%92%AD%E5%9B%9E%E6%94%BE%E4%B8%8B%E8%BD%BD.user.js
   ```

   **Latest**

   ```
   https://raw.githubusercontent.com/Vectg/dingtalk-live-replay-downloader/main/%E9%92%89%E9%92%89%E7%9B%B4%E6%92%AD%E5%9B%9E%E6%94%BE%E4%B8%8B%E8%BD%BD.user.js
   ```

   If GitHub raw is slow, use the Gitee mirror (Latest):

   ```
   https://gitee.com/Vectg/dingtalk-live-replay-downloader/raw/main/%E9%92%89%E9%92%89%E7%9B%B4%E6%92%AD%E5%9B%9E%E6%94%BE%E4%B8%8B%E8%BD%BD.user.js
   ```

   Stable is updated only after confirmation; Latest ships every release. `@updateURL` / `@downloadURL` point to the selected channel branch, so Tampermonkey auto-updates within that channel.

3. On Edge / Chrome, enable **"Allow user scripts"** in the extension details.

> If no panel appears: confirm "Allow user scripts" is on → the script is enabled → hard-reload with `Ctrl+F5` → check the F12 console.

---

## Usage

1. Open a DingTalk replay page; the panel appears at the bottom-right and reads the link automatically.
2. Optionally set filename, format, resolution and clip range; more options live in 更多设置.
3. Press 「下载本页回放」; the file is saved to the browser's default download folder.
4. You can also paste any replay link; 「收起」 shrinks the panel to a bar.

To remux a `.ts` with ffmpeg:

```bash
ffmpeg -i in.ts -c copy -bsf:a aac_adtstoasc out.mp4
```

---

## Known limitations

- Frame-accurate clipping is experimental, works for TS only and downloads the full replay first.
- MP4 output needs to load a remuxing component from the network; use TS if it is unavailable.
- The download halo may feel choppy on 4K / high-DPI displays; enable 光环性能模式.
- Replay links last about 10 days; reopen the replay page after they expire.

---

## Copyright

The script is only for downloading public replays you have the right to keep. Follow DingTalk's Terms of Service; do not redistribute or use commercially.

---

## License

[MIT](LICENSE)
