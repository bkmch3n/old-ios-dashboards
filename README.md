# Old iOS Dashboards

<p align="right"><b>繁體中文</b> | <a href="README.en.md">English</a></p>

家裡的舊 iPhone、iPad 先別丟，拿來當壁掛儀表板剛剛好。

麻煩的是這些機器的 Safari 都很舊，現在的網頁寫法丟上去常常直接白屏，連錯誤訊息都沒有。一個 `=>` 或 `?.` 就夠讓整頁掛掉。這個 repo 把在舊 iOS 上要注意的事整理起來，丟給 AI agent 看，它就知道該怎麼寫。

裡面沒有框架，也沒有要裝的東西，就是一份給 agent 看的說明。儀表板本身由 agent 照你的需求從頭寫。

## 實際成品

下面兩組都是用這套方法做的，一台 2014 年的 iPhone 6 Plus、一台 2011 年的 iPad 2，每天都在用。截圖裡的資料都是假的。

### iPhone 6 Plus · iOS 12 · 控制 Home Assistant

手機直的裝在牆上，畫面轉成橫的，一個房間一頁。所有操作都經過家裡的一台小伺服器，網頁本身不放任何 token。

| 臥室 | 客廳 |
|---|---|
| ![臥室：Apple TV 播放中、專輯封面、音量、情境、窗簾、Dyson 風扇和暖風](screenshots/bedroom.png) | ![客廳：冷氣溫度和風速、情境、窗簾、Dyson 風扇](screenshots/living.png) |

- Apple TV 正在播什麼、專輯封面、音量、播放／暫停
- 情境、窗簾、風扇（風速、暖風溫度、擺頭、自動）
- 螢幕亮度跟著房間的檯燈走，燈關了就全黑，點一下會亮起來
- 全部用 ES5 加 `XMLHttpRequest`，flexbox 加 `-webkit-`，不用 `gap`

![選房間](screenshots/rooms.png)

### iPad 2 · iOS 9 · 資訊看板

![iPad：天氣和一週預報、大時鐘、健身房人數、排班表、接下來的行程](screenshots/ipad.png)

- 天氣、大時鐘、健身房人數、排班表、接下來十個行程
- 行事曆在伺服器先解析好（重複行程也展開），iPad 只拿到一小包 JSON
- 舊 iPad 顯示不了的 emoji，伺服器會先換掉
- 畫面固定 768 × 1024，ES5，螢幕也會跟著兩盞燈自動調暗

## 怎麼用

把這個 repo 丟給你的 agent，再講你要什麼就好，例如：

> 讀一下 https://github.com/bkmch3n/old-ios-dashboards，照 AGENTS.md 做。
> 我有一台 iPad 2 橫掛在廚房牆上，想放時鐘、天氣、今天的行程，
> 還有兩個 Home Assistant 的燈開關。

agent 會：

1. 問你確切的機型和 iOS 版本（如果你沒講）
2. 查出那個版本的 Safari 能跑什麼、不能跑什麼
3. 寫一個小伺服器加一個網頁
4. 告訴你要架在哪、機器怎麼設定成專用顯示，還有怎麼測

## 裡面有什麼

文件都是英文的，反正 agent 看得懂。

| 檔案 | 說明 |
|---|---|
| [AGENTS.md](AGENTS.md) | agent 的作業流程和規則，從這裡開始 |
| [docs/devices.md](docs/devices.md) | 每台機器最後能升到哪個 iOS、對應哪版 Safari |
| [docs/safari-support.md](docs/safari-support.md) | 哪些 JS、CSS、Web API 從哪個 iOS 開始能用 |
| [docs/architecture.md](docs/architecture.md) | 伺服器怎麼當中間人、金鑰放哪、多久抓一次資料、要架在哪 |
| [docs/patterns.md](docs/patterns.md) | 在舊螢幕上好用的寫法：畫面旋轉、調暗、滑桿、出錯時怎麼顯示 |
| [docs/kiosk-setup.md](docs/kiosk-setup.md) | 加到主畫面、引導使用模式、自動鎖定、供電、憑證 |
| [docs/testing.md](docs/testing.md) | 手邊沒機器怎麼測，哪些一定要在實機上看 |

## 為什麼不直接給範本

厲害一點的 agent 本來就寫得出儀表板，它會踩雷的是那些在新瀏覽器上看不到的地方：

- 舊 Safari 不吃哪些語法
- iOS 14.5 以前，flexbox 的 `gap` 根本沒作用
- iOS 9 不信任 Let's Encrypt 的憑證
- 網頁沒辦法調背光，也沒辦法讓螢幕一直亮著

這個 repo 收的就是這些雷。版面跟功能，你跟你的 agent 自己決定。

## 貢獻

發現哪裡寫錯，歡迎開 issue 或 PR，尤其是實機測過的版本資訊。麻煩附上機型和確切的 iOS 版本。

## 授權

MIT
