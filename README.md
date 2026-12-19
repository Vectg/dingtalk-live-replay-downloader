# dingtalk-live-replay-downloader

[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-userscript-blue)](https://www.tampermonkey.net/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Changelog](https://img.shields.io/badge/CHANGELOG-4.3.0-informational)](CHANGELOG.md)

在浏览器内下载钉钉直播**回放**，无需登录钉钉账号. 打开回放页即可下载并保存为 MP4 或 TS.

> 仅用于下载你有权留存的内容.

**中文（默认）** ｜ [English](README.en.md)

---

## 功能

- **免登录**：打开回放页即可使用，全程匿名.
- **MP4 / TS**：默认输出 MP4，也可保存原始 TS.
- **分辨率**：默认最高画质，多码率回放可切换档位.
- **下载队列**：每行一个回放，按顺序下载，单项失败不影响其余.
- **独立批量下载页**：面板「批量下载」或油猴菜单打开新标签页，粘贴多行链接顺序下载；可选单独文件或打包 zip（超过 512 MB 自动改为单独文件）.
- **断点续传**：刷新或关页后可继续；完成后自动校验完整性，支持只重试失败切片.
- **截取**：按时间截取片段；可选帧级精确截取（实验性，仅 TS）.
- **智能调度与预下载**：自动优化并发，打开页面后提前缓存切片.
- **下载控制**：暂停/继续、中断、删除已下载；显示速度、体积与剩余时间.
- **面板**：可拖拽、可收起为横条；支持内嵌右侧栏（实验性）、毛玻璃、深色主题.
- **导出**：诊断日志、m3u8 播放列表、聊天记录（txt / json / csv / html）.
- **aria2（实验性，默认关）**：可将下载任务交给本机 aria2.
- **通知**：完成/失败系统通知与提示音（默认关）.

---

## 安装

1. 安装 [Tampermonkey](https://www.tampermonkey.net/).
2. 选择渠道打开 Raw 地址安装（装好后可在面板「更多设置 → 更新渠道」切换）：

   **稳定版（推荐）**

   ```
   https://raw.githubusercontent.com/Vectg/dingtalk-live-replay-downloader/stable/%E9%92%89%E9%92%89%E7%9B%B4%E6%92%AD%E5%9B%9E%E6%94%BE%E4%B8%8B%E8%BD%BD.user.js
   ```

   **最新版**

   ```
   https://raw.githubusercontent.com/Vectg/dingtalk-live-replay-downloader/main/%E9%92%89%E9%92%89%E7%9B%B4%E6%92%AD%E5%9B%9E%E6%94%BE%E4%B8%8B%E8%BD%BD.user.js
   ```

   国内访问 GitHub raw 慢时可用 Gitee 镜像（最新版）：

   ```
   https://gitee.com/Vectg/dingtalk-live-replay-downloader/raw/main/%E9%92%89%E9%92%89%E7%9B%B4%E6%92%AD%E5%9B%9E%E6%94%BE%E4%B8%8B%E8%BD%BD.user.js
   ```

   稳定版只在确认后更新；最新版随每次发版更新. 脚本的 `@updateURL` / `@downloadURL` 指向对应渠道分支，装过后 Tampermonkey 自动检查更新.

3. Edge / Chrome 还需在扩展详情中开启 **「允许用户脚本」**.

> 面板不出现时：确认「允许用户脚本」已开启 → 脚本已启用 → `Ctrl+F5` 强制刷新 → 查看 F12 Console.

---

## 使用

1. 打开钉钉回放页，右下角出现面板并自动读取链接.
2. 按需设置文件名、格式、分辨率与截取时间；更多选项在「更多设置」.
3. 点「下载本页回放」，完成后文件保存到浏览器默认下载目录.
4. 也可粘贴任意回放链接下载；点「收起」可缩成横条.

`.ts` 可用 ffmpeg 重封装：

```bash
ffmpeg -i in.ts -c copy -bsf:a aac_adtstoasc out.mp4
```

---

## 已知限制

- 帧级精确截取为实验性功能，仅支持 TS，且需先下载完整回放.
- MP4 输出需要联网加载转封装组件；网络受限或加载失败时请改用 TS.
- 4K / 高 DPI 屏上如觉下载光环动画卡顿，可开启「光环性能模式」.
- 回放链接有效期约 10 天，过期后重新打开回放页获取.

---

## 版权提示

脚本仅用于下载你有权留存的公开回放. 请遵守钉钉《用户协议》，不要传播或用于商业用途.

---

## 许可

[MIT](LICENSE)
