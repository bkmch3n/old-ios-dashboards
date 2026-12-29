# Instructions for AI agents

Your user wants a dashboard on an old iPhone, iPad or iPod touch. Follow these steps in order. The rules in each step matter more than the visual design.

## 1. Find out what you're building for

Ask for anything the user hasn't told you:

- **Device model and iOS version.** The version is in Settings > General > About > Software Version. Don't guess it from the model: many devices were never updated to their last version.
- **Orientation and mounting.** Note whether it's portrait or landscape, and whether it's in a fixed mount. A mount may cover an edge of the screen or the Home button.
- **What goes on it.** Ask which tiles, read-only or with controls, and the data sources (Home Assistant, weather, calendar, transit, a local API).
- **Where it will be served from.** Options are a home server, a NAS, a Raspberry Pi, a VPS, or the hosting included with an agent platform. See [docs/architecture.md](docs/architecture.md#hosting) before you agree to one.
- **Who else is on the network.** Find out if anyone else can reach the dashboard and who that is.

Then look up the device in [docs/devices.md](docs/devices.md). Its iOS version tells you the Safari version, and [docs/safari-support.md](docs/safari-support.md) tells you what that Safari can run. **Write the resulting limits into the project's README before writing any code**, so later changes keep to them.

## 2. Build within those limits

- **One small server plus static pages.** The server fetches data, holds every secret, and exposes a few same-origin `/api/...` endpoints that return only what the page needs. The page never talks to Home Assistant or any third-party API directly.
- **Write the page in plain HTML, CSS and JavaScript at the device's level.** For iOS 12 and older, use ES5 with no build step. A transpiler (Babel with the device as its target) is acceptable only if the user wants a build step. Even then, check the output, because polyfills for `fetch` and `Promise` are easy to miss.
- **Use `XMLHttpRequest`** unless the device has `fetch` (iOS 10.3+). Always set a timeout and handle failure.
- **Use a fixed canvas sized for the device** (see [docs/patterns.md](docs/patterns.md#layout)). Don't build a responsive layout for screen sizes that will never show it.
- **Keep it light.** A 2011 iPad has 512 MB of RAM. Don't use frameworks, web fonts, large images or animations that run all the time. Cap image sizes on the server.

## 3. Rules that are not up to taste

1. **Secrets stay on the server.** API tokens, Home Assistant long-lived tokens and calendar URLs with keys never go in HTML, JavaScript, query strings or logs. If the page needs data, the server fetches it.
2. **The server allows only listed actions.** For controls, the server accepts a fixed list of named actions (`light_on`, `scene`, with value ranges) and maps each one to exactly one device call. Never pass through a service name, an entity ID or a URL that came from the page.
3. **Nothing presses buttons by itself.** Automations belong in the home system, not in the dashboard. The page may change its own display (for example dimming), but it must not control devices on its own.
4. **Controls stay on the home network.** If the dashboard can control anything, don't expose it to the internet without authentication in front of it. See [docs/architecture.md](docs/architecture.md#hosting).
5. **Fail visibly, not blankly.** Each tile shows "Unavailable" or the last known value with its age. It must never show an empty screen or a spinner that never stops.
6. **Ask before you assume entity IDs, units or device behaviour.** Use a clearly marked stand-in, then confirm it with the user. Mark each stand-in in the code.

## 4. Test, then hand over

- Check every script with an ES5 (or target-level) parser before calling it done. See [docs/testing.md](docs/testing.md).
- Run the server against mocked data sources, including failure cases: timeout, HTTP 500, malformed JSON, and a device that is unavailable.
- Tell the user exactly what to check on the real device. Desktop Safari and Chrome's device mode do not reproduce old WebKit.
- Give them the kiosk steps from [docs/kiosk-setup.md](docs/kiosk-setup.md).
- List every guess you made, where it is in the code, and what breaks if it's wrong.

## 5. When you change it later

Read the limits in the project's README first. The most common regression is a modern construct slipping in during a small edit: an arrow function, `const`, template literals, or `gap`. The parser check catches the JavaScript ones; review the CSS by hand.
