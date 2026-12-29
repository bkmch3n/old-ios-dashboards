# Testing

Old WebKit can't be reproduced in a modern browser. Desktop Safari, Chrome's device mode and the current iOS Simulator are all too new. Test in three layers.

## 1. Static checks (every change)

- **JavaScript syntax at the target level.** Pull each inline `<script>` out of the HTML and parse it with the target ECMAScript version, for example with [acorn](https://github.com/acornjs/acorn):

  ```sh
  npx acorn --ecma5 --silent page-script.js   # fails on =>, const, `...`, ?., class
  ```

  Use `--ecma2015`/`--ecma2017` for iOS 10.3–12 if you chose that level. This catches the error that blanks the whole page.

- **Banned APIs.** Grep for `fetch(`, `Promise`, `async `, `Object.entries`, `?.`, `??`, `.includes(`, `padStart` and similar, set by the target level in [safari-support.md](safari-support.md).
- **CSS.** Grep for `gap:`, `inset:`, `aspect-ratio`, `:is(`, and `var(--` (below iOS 9.3). Check that every `display: flex` has `display: -webkit-flex` before it if you target iOS 7–8.

## 2. Server tests against mocks

- Run the server against a fake upstream: a tiny HTTP server returning canned Home Assistant or weather JSON.
- Include the failures: timeout, HTTP 500, malformed JSON, `unavailable` states, a huge response, and a non-image where an image should be.
- Check that replies contain only the allowed fields, and that the command endpoint rejects unknown actions and out-of-range values.
- Check that no secret appears in any reply or log line.

## 3. Page logic in a fake browser

For logic that doesn't need rendering (dimming bands, debounce, optimistic holds), run the page script in Node's `vm` module. Give it a stub `document`, `XMLHttpRequest`, `Date` and `setTimeout`, and step through the cases. It's quick and catches logic slips before anyone touches the device.

## 4. On the device (only the user can do this)

Tell the user exactly what to check, for example:

- the page loads from the Home Screen icon with no blank areas
- each tile shows data, and each shows "Unavailable" when its source is stopped
- buttons respond to the first tap, and sliders drag smoothly
- nothing is cut off under a mount or the status bar
- it's still updating after an hour, and after the screen has been off

## Feature check page

A one-off page helps when the version is uncertain or a feature's behaviour is in doubt. Have it print `navigator.userAgent` and test results such as `typeof fetch`, `CSS.supports && CSS.supports('gap', '1px')`, and `try { eval('a => a') } catch (e) {}`. Load it once on the device and record the result in the project README.

## Remote debugging

Safari's Web Inspector (Mac Safari > Develop menu, device connected by cable, Settings > Safari > Advanced > Web Inspector on the device) works with old devices. Use the Mac Safari version from that era if the current one refuses to connect.
