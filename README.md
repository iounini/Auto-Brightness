# Mac 雙螢幕影片亮度 / Dual-Screen Video Brightness for Mac

[繁體中文](#繁體中文) · [English](#english)

![播放螢幕調亮、另一台調暗 / The video display brightens and the other display dims](./video-brightness-overview.svg)

## 繁體中文

在 Chrome 全螢幕播放影片時，這個 Mac 選單列工具會自動調亮播放螢幕、調暗另一台。退出全螢幕後，兩台螢幕會恢復原本亮度。

### 下載與安裝

安裝檔發布後會放在 [GitHub Releases](https://github.com/iounini/video-brightness/releases)。

1. 下載 ZIP 並解壓縮，再將「影片亮度.app」移到「應用程式」。
2. 在 Chrome 選單列選擇「顯示方式 → 開發人員 → 允許來自 Apple Events 的 JavaScript」。
3. 開啟「影片亮度.app」。macOS 詢問是否允許控制 Google Chrome 時，選「允許」。
4. 按下 Chrome 影片播放器的全螢幕按鈕。若要登入時自動開啟，可在選單列勾選「開機啟動」。

### 系統需求與支援範圍

- Apple Silicon Mac、macOS 13 或更新版本、Google Chrome，以及兩台延伸模式螢幕。
- 偵測 Chrome 最前方視窗的目前分頁。部分跨來源嵌入影片可能無法偵測。
- 硬體亮度控制依螢幕與接線而異。副螢幕若無法調整硬體亮度，會使用暗幕。播放螢幕若無法調亮，會維持目前亮度。
- 目前的安裝檔尚未經 Apple 公證。

## English

This Mac menu bar utility brightens the display playing a full-screen video in Chrome and dims the other one. It restores both displays to their previous brightness when you exit full screen.

### Download and install

The installer will be available on [GitHub Releases](https://github.com/iounini/video-brightness/releases) once published.

1. Download and extract the ZIP, then move “影片亮度.app” to Applications.
2. In Chrome’s menu bar, choose **View → Developer → Allow JavaScript from Apple Events**.
3. Open the app. When macOS asks whether it can control Google Chrome, choose **Allow**.
4. Use the Chrome video player’s full-screen button. To start the app when you sign in, enable **開機啟動** (Launch at Login) from its menu bar icon.

### Requirements and compatibility

- An Apple silicon Mac running macOS 13 or later, Google Chrome, and two displays in extended mode.
- Detection checks the active tab in Chrome’s frontmost window. Some cross-origin embedded players may go undetected.
- Hardware brightness control depends on the display and connection. If hardware dimming is unavailable, the second display uses a dark overlay. The video display stays at its current brightness if hardware brightening is unavailable.
- The current installer has not been notarized by Apple.
