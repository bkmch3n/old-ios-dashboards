# Old iOS Dashboards

<p align="right"><b>繁體中文</b> | <a href="README.en.md">English</a></p>

家裡的舊 iPhone、iPad 先別丟，拿來當壁掛儀表板剛剛好。

這些舊機器跑不動現在的網頁，所以我整理了一份說明，丟給 AI agent 看，它就能幫你做出一個在舊機器上順順跑的儀表板。

## 實際成品

一台 iPhone 6 Plus、一台 iPad 2，每天都在用。（截圖裡的資料是假的）

### iPhone 6 Plus：控制家裡的設備

一個房間一頁，可以看 Apple TV 在播什麼、切換燈光情境、開關窗簾、調風扇和暖氣。房間的燈調暗，螢幕也會跟著暗下來。

| 臥室 | 客廳 |
|---|---|
| ![臥室](screenshots/bedroom.png) | ![客廳](screenshots/living.png) |

### iPad 2：資訊看板

天氣、時鐘、健身房人數、排班表和接下來的行程，一眼就看得到。

![iPad](screenshots/ipad.png)

## 怎麼用

把這個 repo 丟給你的 AI agent，再講你想要什麼，例如：

> 讀一下 https://github.com/bkmch3n/old-ios-dashboards，照 AGENTS.md 做。
> 我有一台 iPad 2 掛在廚房牆上，想放時鐘、天氣、今天的行程，還有兩個燈的開關。

agent 會先問你機型和 iOS 版本，再幫你做好儀表板，最後告訴你怎麼架起來、怎麼把機器設定成專用的顯示器。

給 agent 看的細節都在 [AGENTS.md](AGENTS.md) 和 [docs](docs/) 資料夾裡（英文）。

## 貢獻

發現哪裡寫錯，歡迎開 issue 或 PR。

## 授權

MIT
