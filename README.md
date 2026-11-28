# Mac 雙螢幕影片亮度

Chrome 全螢幕播放影片時，自動調亮播放螢幕、調暗另一台。退出全螢幕後恢復原本亮度。

## 下載與安裝

1. 到 [GitHub Releases](https://github.com/iounini/video-brightness/releases) 下載 ZIP，解壓縮後將「影片亮度.app」移到「應用程式」。
2. 在 Chrome 選單列選擇「顯示方式 → 開發人員 → 允許來自 Apple Events 的 JavaScript」。
3. 開啟「影片亮度.app」。當 macOS 詢問是否允許控制 Google Chrome 時，選「允許」。
4. 在 Chrome 按下播放器的全螢幕按鈕。需要登入時自動開啟，可在選單列點選圖示並勾選「開機啟動」。

## 系統需求與支援範圍

- Apple Silicon Mac，macOS 13 或更新版本，兩台延伸模式螢幕。
- Google Chrome 最前方視窗的目前分頁。部分跨來源嵌入影片可能無法偵測。
- 硬體亮度控制依螢幕與接線而異。副螢幕若無法調整硬體亮度，會使用暗幕。播放螢幕若無法調亮，會維持目前亮度。
- 目前發布的 App 尚未經 Apple 公證。
