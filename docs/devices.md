# Devices, last iOS versions and Safari

Safari's version follows iOS: iOS 12 ships Safari 12, iOS 9.3 ships Safari 9.1, and so on. **Every browser on iOS uses Safari's engine (WebKit),** so installing Chrome or Firefox on the device doesn't give it a newer engine.

Use the version the device is *actually* running (Settings > General > About), not its maximum. A device that was never updated may be well behind the table below.

Point releases checked in December 2026. Apple still occasionally ships security or certificate updates to old lines; for example iOS 12.5.8 came out in January 2026 to keep activation, iMessage and FaceTime working. Check [Apple's security releases page](https://support.apple.com/en-us/100100) for anything newer.

## iPhone

| Model | Last iOS | Safari | Engine level, in short |
|---|---|---|---|
| iPhone 4 | 7.1.2 | 7 | ES5, `-webkit-` flexbox |
| iPhone 4s | 9.3.6 | 9.1 | ES5, flexbox, CSS variables |
| iPhone 5, 5c | 10.3.4 (5c: 10.3.3) | 10.1 | ES2015+, `fetch`, Grid |
| iPhone 5s, 6, 6 Plus | 12.5.8 | 12.1 | ES2017, no `?.`, no flex `gap` |
| iPhone 6s, 6s Plus, SE (1st), 7, 7 Plus | 15.8.8 | 15 | Close to modern |
| iPhone 8, 8 Plus, X | 16.7.15 | 16 | Modern |

## iPad

| Model | Last iPadOS/iOS | Safari | Engine level, in short |
|---|---|---|---|
| iPad (1st) | 5.1.1 | 5.1 | Very limited; plain HTML and ES5 only |
| iPad 2, iPad (3rd), iPad mini (1st) | 9.3.5 (Wi-Fi) / 9.3.6 (cellular) | 9.1 | ES5, flexbox, CSS variables |
| iPad (4th) | 10.3.3 (Wi-Fi) / 10.3.4 (cellular) | 10.1 | ES2015+, `fetch`, Grid |
| iPad Air (1st), iPad mini 2, mini 3 | 12.5.8 | 12.1 | ES2017, no `?.`, no flex `gap` |
| iPad Air 2, iPad mini 4 | 15.8.8 | 15 | Close to modern |
| iPad (5th), iPad Pro 9.7", Pro 12.9" (1st) | 16.7.15 | 16 | Modern |
| iPad (6th), iPad Pro 10.5", Pro 12.9" (2nd) | 17.7.11 | 17 | Modern |

## iPod touch

| Model | Last iOS | Safari |
|---|---|---|
| iPod touch (5th) | 9.3.5 | 9.1 |
| iPod touch (6th) | 12.5.8 | 12.1 |
| iPod touch (7th) | 15.8.x | 15 |

## Screens (CSS pixels)

Design in CSS pixels. Retina devices have 2× or 3× as many device pixels, which matters only for image sharpness.

| Device | Portrait (w × h) | Notes |
|---|---|---|
| iPhone 4 / 4s | 320 × 480 | |
| iPhone 5 / 5s / SE (1st) / iPod 5th–7th | 320 × 568 | |
| iPhone 6 / 6s / 7 / 8 | 375 × 667 | |
| iPhone 6 Plus / 6s Plus / 7 Plus / 8 Plus | 414 × 736 | 3×; landscape is 736 × 414 |
| iPhone X | 375 × 812 | Notch: use `env(safe-area-inset-*)` |
| iPad (all 9.7"), iPad mini 1–4, iPad Air 1–2 | 768 × 1024 | |
| iPad Pro 10.5" | 834 × 1112 | |
| iPad Pro 12.9" | 1024 × 1366 | |

A Home Screen web app gets the full screen apart from the status bar (20 px on pre-X devices). In Safari with its toolbars showing, you get noticeably less, so build for the Home Screen app (see [kiosk-setup.md](kiosk-setup.md)).

## Hardware limits to plan around

- **Memory.** iPad 2 and iPhone 4s have 512 MB; iPhone 5s/6 and iPad Air have 1 GB. Old Safari reloads tabs that use too much memory, so keep the DOM small and images capped.
- **No haptics from the web.** Before iPhone 7 there is no Taptic Engine, and Safari has never supported `navigator.vibrate`. Use visual press feedback instead.
- **Batteries.** A device on charge all day, every day, may swell its battery over time. See [kiosk-setup.md](kiosk-setup.md#power).
