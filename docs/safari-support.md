# What each iOS Safari supports

Each table gives the **first iOS version** with working support, checked against MDN's browser-compat-data (v8.1.14, December 2026) except the emoji and TLS notes. Anything below that version doesn't have the feature. If a feature matters, check it on [caniuse.com](https://caniuse.com) and on the device itself (see [testing.md](testing.md#feature-check-page)). Where a row says "partial" or "buggy", assume it doesn't work and use the fallback.

The safe baselines:

| Device runs | Write to this level |
|---|---|
| iOS 7–9 | ES5, `-webkit-` prefixed flexbox alongside the unprefixed form, `XMLHttpRequest` |
| iOS 10.3–12 | ES2015–2017 is fine, but no `?.`/`??`, no flex `gap`, and no modern CSS selectors |
| iOS 15+ | Nearly modern. Check the specific newer feature you want |

Many builders choose ES5 for everything up to iOS 12, so one style of code runs on every old device. This guide's examples do the same.

## JavaScript

| Feature | First iOS | Fallback |
|---|---|---|
| ES5 (`JSON`, `Array.prototype.forEach`, strict mode) | 6 | — |
| `Promise` | 8 | callbacks |
| `Function.prototype.bind` | 6 | — |
| Template literals | 9 | string `+` |
| The full ES2015 core: `let`, arrow functions, default parameters (classes from 9, destructuring and spread from 8, `const` from 5 but with old scoping) | 10 | `var`, `function` |
| `fetch` | 10.3 | `XMLHttpRequest` |
| `async` / `await` | 10.3 | callbacks |
| `<script type="module">` | 10.3, but 10.3 also runs `nomodule` scripts; clean from 11 | a single plain script |
| `Object.entries` / `Object.values`, `String.prototype.padStart` | 10.3 | write small helpers |
| `Array.prototype.includes` | 9 | `indexOf(x) !== -1` |
| Object spread `{...a}` | 11.3 | copy the keys in a loop |
| `Array.prototype.flat` / `flatMap` | 12 | loops |
| Optional chaining `?.`, nullish `??` | 13.4 | `a && a.b`, an explicit null check |
| `Intl.DateTimeFormat` | 10 | format dates by hand |
| `AbortController` | 12.2 (partial on 11.3) | `xhr.abort()` |
| `URLSearchParams` | 10.3 | parse by hand |
| `String.prototype.replaceAll` | 13.4 | `split(a).join(b)` |

**Date parsing traps (all old versions):** `new Date('2026-01-02 10:00')` gives `Invalid Date` in Safari. Use `'2026-01-02T10:00:00'` plus an explicit offset, or build the date from numbers. Date-only ISO strings are parsed as UTC, not local time.

**A syntax error kills the whole script.** One unsupported construct means nothing in that `<script>` runs, including the code before it. Split independent features into separate `<script>` blocks so one failure doesn't blank every tile.

## CSS

| Feature | First iOS | Fallback / note |
|---|---|---|
| Flexbox, `-webkit-` prefixed | 7 | write `display: -webkit-flex; display: flex;` and prefix every flex property |
| Flexbox unprefixed | 9 | keep the prefixes anyway if you support iOS 7–8 |
| Flex `gap` | 14.5 | margins on the children |
| CSS Grid | 10.3 | flexbox |
| CSS custom properties (`var(--x)`) | 9.3 | literal values |
| `calc()` | 7 (`-webkit-calc` on 6) | — |
| `vw` / `vh` | 6 (`100vh` can be taller than the visible area in Safari with toolbars) | `100%` heights on `html, body`; see [patterns.md](patterns.md#layout) |
| `position: sticky` | `-webkit-sticky` 7, unprefixed 13 | — |
| `object-fit` | 10 | background-image with `background-size: cover` |
| `-webkit-backdrop-filter` (blur) | 9 (unprefixed 18) | translucent background; it's expensive on old GPUs |
| `env(safe-area-inset-*)` | 11.3 (`constant()` on 11.0–11.2) | only needed on notched devices |
| `prefers-color-scheme` | 13 | just design for dark |
| `:is()`, `:where()` | 14 (`:matches()` from 9) | write out the selectors |
| `:focus-visible` | 15.4 | — |
| `aspect-ratio` | 15 | padding-top percentage trick |
| `touch-action: manipulation` | 9.3 | `width=device-width` viewport (also removes the tap delay on 9.3+) |
| `inset: 0` | 14.5 | `top/right/bottom/left: 0` |
| WOFF2 fonts | 10 | system font: `-apple-system, "Helvetica Neue", sans-serif` |
| SVG, inline and as `<img>` | all | prefer inline SVG icons to icon fonts |

## Web APIs a dashboard might want

| API | Status | What to do instead |
|---|---|---|
| Screen brightness | Never available to web pages | Black overlay ([patterns.md](patterns.md#screen-dimming)) |
| Keep the screen awake (Wake Lock) | iOS 16.4+, Home Screen apps from 18.4 | Auto-Lock "Never" plus Guided Access ([kiosk-setup.md](kiosk-setup.md)) |
| Vibration / haptics | Never in Safari | Visual press feedback |
| Fullscreen API | Not on iPhone; iPad partial (prefixed from 12) | Add to Home Screen as a web app |
| Service workers / offline | 11.3 | not needed for a LAN dashboard |
| WebSocket | all (current protocol from 6) | long-polling or plain polling also work |
| `EventSource` (server-sent events) | 5 | polling |
| `localStorage` | all, but throws in Private Browsing on iOS 10 and older | wrap in `try/catch` |
| Notifications / web push | 16.4+, Home Screen apps only | — |
| `visibilitychange` | 7, unreliable before 14.5 | also listen for `pageshow` / `focus` |

## Emoji and text

Old iOS versions only have the emoji that existed when they shipped. Newer emoji show as an empty box, and some text symbols render as colour emoji. For iOS 9 and older, keep emoji out of data from third-party sources (calendar titles, for example) or replace them on the server based on the user agent. For icons, use inline SVG rather than emoji or Unicode symbols.

## Networking and TLS

- iOS 9 supports TLS 1.2 but has an old set of root certificates. Certificates from Let's Encrypt (and from other CAs newer than about 2016) are **not trusted** on iOS 9 and older. iOS 10–12 may also fail on newer certificate chains. On a LAN, plain HTTP to a local server is the most reliable. See [kiosk-setup.md](kiosk-setup.md#certificates).
- Old Safari fails on some modern TLS configurations (TLS 1.3 only, or reduced cipher lists). If a hosting platform enforces those, an old device can't load the page at all.
