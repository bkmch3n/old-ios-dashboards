# Old iOS Dashboards

<p align="right"><a href="README.md">繁體中文</a> | <b>English</b></p>

A showcase of dashboards running on old iPhones and iPads, and a guide for AI coding agents that build wall or desk dashboards for old iPhones, iPads and iPod touches.

These devices still have good screens, but they're stuck on old Safari versions. A modern web page usually fails on them, often silently: one `=>` or `?.` in a script stops the whole page with a blank screen. This repo gives an agent the facts and patterns it needs to get the dashboard right the first time.

It isn't a framework and has no code to install. The agent reads it and then builds your dashboard from scratch.

## Showcase

Two dashboards built this way, running every day on devices from 2011 and 2014. The screenshots use made-up data.

### iPhone 6 Plus · iOS 12 · Home Assistant controls

A portrait-mounted phone showing a landscape layout, one page per room. Everything goes through a small server, and the page itself never holds a token.

| Bedroom | Living room |
|---|---|
| ![Bedroom: Apple TV now playing with album art and volume, scene buttons, curtain, Dyson fan with heat controls](screenshots/bedroom.png) | ![Living room: air conditioner with setpoint and fan speed, scenes, curtain position, Dyson fan](screenshots/living.png) |

- Apple TV now playing, with album art, volume and play/pause
- Scenes, curtain, and fan speed with heat target, oscillation and auto mode
- The screen dims itself to follow a lamp in the room; a tap wakes it from black
- ES5 with `XMLHttpRequest`, `-webkit-` flexbox, no `gap`

![Room picker](screenshots/rooms.png)

### iPad 2 · iOS 9 · Information display

![iPad: weather with hourly and 7-day forecast, large clock, gym occupancy, work schedule, upcoming calendar events](screenshots/ipad.png)

- Weather, a large clock, a gym occupancy counter, a shift roster and the next ten calendar events
- The server parses calendar feeds and expands recurring events, so the iPad gets small JSON
- Emoji the old iPad can't draw are swapped out on the server
- A fixed 768 × 1024 canvas, ES5, and dims itself to follow two room lights

## How to use it

Give your agent this repo and say what you want, for example:

> Read https://github.com/bkmch3n/old-ios-dashboards and follow AGENTS.md.
> I have an iPad 2 on the kitchen wall, landscape. I want a clock, the weather,
> today's calendar and two Home Assistant light switches.

The agent then:

1. asks for the exact device model and iOS version, if you didn't give them
2. works out what that version of Safari can and can't run
3. builds a small server plus one page
4. explains how to host it, set up the device as a kiosk, and test it

## What's inside

| File | What it covers |
|---|---|
| [AGENTS.md](AGENTS.md) | The build process and rules the agent follows. Start here. |
| [docs/devices.md](docs/devices.md) | Each device, its last iOS version, and its Safari version |
| [docs/safari-support.md](docs/safari-support.md) | Which JavaScript, CSS and web APIs work from which iOS version |
| [docs/architecture.md](docs/architecture.md) | Server-side proxy, secrets, polling, and hosting choices |
| [docs/patterns.md](docs/patterns.md) | Layout and UI patterns that work on old screens: rotation, screen dimming, sliders, error states |
| [docs/kiosk-setup.md](docs/kiosk-setup.md) | Home Screen web app, Guided Access, Auto-Lock, power, and certificates |
| [docs/testing.md](docs/testing.md) | How to test without the device, and what only the device can show |

## Why a guide and not a template

A capable agent can build a dashboard without help. It fails on the details it can't see from a modern browser:

- which syntax the device's Safari rejects
- that `gap` does nothing in flexbox before iOS 14.5
- that a Let's Encrypt certificate is untrusted on iOS 9
- that a web page can't change the backlight or keep the screen awake

Those details are what this repo collects. Layout and features are left to you and your agent.

## Contributing

Corrections are welcome, especially version facts checked on a real device. Please include the device model and the exact iOS version you tested on.

## License

MIT
