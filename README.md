# Everything Web UI

一个基于 [Everything](https://www.voidtools.com/) HTTP 服务器的现代化 Web 界面，支持文件浏览、搜索、视频播放和批量下载。

## 功能

- **🔍 即时搜索** — 全局文件搜索，毫秒级响应
- **📁 文件浏览器** — 面包屑导航、磁盘入口、目录树浏览
- **🎬 媒体播放器** — 基于 ArtPlayer，支持视频/音频播放，自动加载同目录字幕（SRT/ASS/VTT）
- **📥 多选下载** — 复选框批量选择，一键下载
- **⬆️⬇️ 列排序** — 按名称、类型（扩展名）、大小、修改日期排序
- **🌙 深色 UI** — 现代暗色主题，响应式设计
- **⌨️ 键盘快捷键** — `Ctrl+K` 搜索、`Ctrl+A` 全选、`Esc` 取消选择等

## 部署

1. 在 Everything 设置中开启 HTTP 服务器（端口 80）
2. 将 `http_server_home` 指向本目录（如 `C:\EverythingHTTP`）
3. 设置 `http_server_default_page=index.html`
4. 重启 Everything，访问 `http://localhost`

## 依赖

所有依赖已内置在本仓库中，无需联网：

- [ArtPlayer](https://artplayer.org/) — HTML5 视频播放器 (artplayer.js/css)
- [hls.js](https://github.com/video-dev/hls.js) — HLS 流媒体支持 (hls.min.js)

## 项目结构

```
├── index.html        # 首页 — 磁盘入口 + 全局搜索
├── browse.html       # 文件浏览器 — 目录浏览、排序、多选下载
├── player.html       # 媒体播放器 — 视频/音频播放、字幕支持
├── artplayer.js/css  # ArtPlayer 播放器库
├── hls.min.js        # HLS 支持库
└── LICENSE           # MIT 协议
```

## 依赖协议

| 依赖 | 协议 | 版权 |
|------|------|------|
| [ArtPlayer](https://github.com/zhw2590582/ArtPlayer) | MIT | © 2017-2026 Harvey Zhao |
| [hls.js](https://github.com/video-dev/hls.js) | Apache 2.0 | © video-dev |

## 协议

MIT License — 本项目代码以 MIT 协议开源，包含的第三方库遵循各自的协议条款。
