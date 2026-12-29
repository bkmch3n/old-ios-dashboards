# Old iOS Dashboards

<p align="right"><b>繁體中文</b> | <a href="README.en.md">English</a></p>

這裡展示了幾個在舊 iPhone 和 iPad 上執行的儀表板，也是一份給 AI 程式代理（AI coding agent）的指南，幫助它們為舊 iPhone、iPad 和 iPod touch 打造壁掛或桌上型儀表板。

這些裝置的螢幕依然很好，但都停在舊版的 Safari。現代網頁在它們上面通常會出問題，而且往往沒有任何提示：腳本裡只要有一個 `=>` 或 `?.`，整個頁面就會變成一片空白。這個 repo 提供代理所需的資料和做法，讓它第一次就把儀表板做對。

這不是框架，也沒有要安裝的程式碼。代理讀完之後，會從頭幫你做出你的儀表板。

## 作品展示

以下兩個儀表板都是用這個方法做的，每天都在 2011 年和 2014 年的裝置上執行。截圖中的資料都是虛構的。

### iPhone 6 Plus · iOS 12 · Home Assistant 控制

手機直立安裝，畫面以橫向版面顯示，每個房間一頁。所有請求都經過一個小型伺服器，頁面本身從不持有任何 token。

| 臥室 | 客廳 |
|---|---|
| ![臥室：Apple TV 正在播放，顯示專輯封面和音量，情境按鈕、窗簾，以及具暖風控制的 Dyson 風扇](screenshots/bedroom.png) | ![客廳：冷氣的設定溫度和風速、情境、窗簾位置、Dyson 風扇](screenshots/living.png) |

- Apple TV 正在播放的內容，包含專輯封面、音量和播放／暫停
- 情境、窗簾，以及風扇的風速、暖風目標溫度、擺頭和自動模式
- 螢幕會依房間裡一盞燈的亮度自動調暗；全黑時輕點一下即可喚醒
- ES5 搭配 `XMLHttpRequest`、`-webkit-` flexbox，不使用 `gap`

![房間選單](screenshots/rooms.png)

### iPad 2 · iOS 9 · 資訊顯示

![iPad：天氣（逐時與七日預報）、大時鐘、健身房人數、排班表、近期行事曆活動](screenshots/ipad.png)

- 天氣、大時鐘、健身房人數、排班表，以及最近的十個行事曆活動
- 由伺服器解析行事曆並展開重複活動，iPad 只需接收精簡的 JSON
- 舊 iPad 無法顯示的表情符號，會在伺服器端先替換掉
- 固定 768 × 1024 畫布、ES5，並會依兩盞燈的狀態自動調暗螢幕

## 使用方式

把這個 repo 交給你的代理，再告訴它你想要什麼，例如：

> 請閱讀 https://github.com/bkmch3n/old-ios-dashboards 並依照 AGENTS.md 進行。
> 我有一台 iPad 2 橫放在廚房牆上，想要時鐘、天氣、
> 今天的行事曆，以及兩個 Home Assistant 電燈開關。

接著代理會：

1. 如果你沒提供，先詢問確切的裝置型號和 iOS 版本
2. 判斷該版本的 Safari 能執行什麼、不能執行什麼
3. 做出一個小型伺服器和一個頁面
4. 說明如何架設、如何把裝置設定成 kiosk（專用顯示）模式，以及如何測試

## 內容

指南本身以英文撰寫，AI 代理都能直接閱讀。

| 檔案 | 內容 |
|---|---|
| [AGENTS.md](AGENTS.md) | 代理要遵循的製作流程和規則。從這裡開始。 |
| [docs/devices.md](docs/devices.md) | 各裝置的最後 iOS 版本與對應的 Safari 版本 |
| [docs/safari-support.md](docs/safari-support.md) | 哪些 JavaScript、CSS 和 Web API 從哪個 iOS 版本開始支援 |
| [docs/architecture.md](docs/architecture.md) | 伺服器端代理、密鑰、輪詢，以及架設方式的選擇 |
| [docs/patterns.md](docs/patterns.md) | 適用於舊螢幕的版面與介面做法：旋轉、螢幕調暗、滑桿、錯誤狀態 |
| [docs/kiosk-setup.md](docs/kiosk-setup.md) | 主畫面網頁 App、引導使用模式、自動鎖定、電源和憑證 |
| [docs/testing.md](docs/testing.md) | 沒有裝置時如何測試，以及哪些只能在裝置上確認 |

## 為什麼是指南而不是範本

有能力的代理不靠幫忙也能做出儀表板。它出錯的地方，是那些在現代瀏覽器上看不到的細節：

- 裝置上的 Safari 不接受哪些語法
- iOS 14.5 之前，flexbox 的 `gap` 完全沒有作用
- Let's Encrypt 的憑證在 iOS 9 上不被信任
- 網頁無法調整背光，也無法讓螢幕保持常亮

這個 repo 收集的就是這些細節。版面和功能就交給你和你的代理決定。

## 參與貢獻

歡迎指正，特別是在實機上驗證過的版本資訊。請附上裝置型號和測試時的確切 iOS 版本。

## 授權

MIT
