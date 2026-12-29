# Patterns that work on old screens

Snippets are ES5 and CSS that works on iOS 9 and newer, unless noted.

## Layout

Use a fixed canvas, not a responsive layout. The device never changes, so size the page for it exactly.

```css
html, body { margin: 0; width: 100%; height: 100%; overflow: hidden; position: fixed; }
#app { width: 100%; height: 100%; display: -webkit-flex; display: flex;
       -webkit-flex-direction: column; flex-direction: column; }
```

- `position: fixed` on `html, body` stops the rubber-band scroll that drags a kiosk page around.
- For a fixed iPad canvas, `<meta name="viewport" content="width=768, user-scalable=no">` plus fixed pixel sizes is simple and reliable.
- Spacing between flex children: use margins (`margin-right` on every item except the last), not `gap`.
- Leave a blank strip on any edge a mount or case covers.

### Portrait mount, landscape layout

If the device is mounted portrait but you want a landscape layout, rotate the canvas. Rotating doesn't depend on the orientation lock:

```css
@media screen and (orientation: portrait) {
  #app { position: absolute; left: 0; top: 0; width: 100vh; height: 100vw;
         -webkit-transform-origin: top left; transform-origin: top left;
         -webkit-transform: rotate(-90deg) translateX(-100%);
                 transform: rotate(-90deg) translateX(-100%); }
}
```

Use `rotate(90deg) translateY(-100%)` to turn it the other way. Touches follow the rotated elements correctly. Range sliders also work, but they drag along the screen's axis, so test them.

## Screen dimming

Web pages can't change the backlight. A black overlay that lets touches through works well:

```html
<div id="dimmer"></div>
<style>
  #dimmer { position: fixed; top: 0; right: 0; bottom: 0; left: 0; z-index: 50;
            background: #000; opacity: 0; pointer-events: none;
            -webkit-transition: opacity .6s; transition: opacity .6s; }
</style>
```

Set `opacity` from script. Variations that work well:

- **Manual:** a button steps through levels (35 / 60 / 80%), saved in `localStorage` inside `try/catch`.
- **Follow a light:** the server exposes the brightness of one room light, and the page maps it to bands. For example: light above 50% means full screen, 50% or less means the screen at 60%, light off means black.
- **Black means asleep:** at full black, set `pointer-events: auto` so the first tap only wakes the screen (to a dim level for ~20 s) and can't press a control by accident in the dark.
- **Unknown light state:** if the light is unavailable or the request fails, keep the current level. Don't flash to full.

On an LCD the backlight still glows behind full black. Suggest the user also lowers the device's own brightness once.

## Controls

- **Buttons:** at least 44 × 44 px. Older iOS doesn't show `:active` styles unless the page has a touch listener, so add `document.addEventListener('touchstart', function () {}, true);`.
- **Sliders** (`<input type="range">`): update the label on `input`, send the value on `change` (release) only, and ignore polls while dragging.
- **Steppers** (+/− temperature): update the display at once and send after ~800 ms without a press, so five taps become one request.
- **Toggles that mirror a device:** draw them from the device's reported state, not from the last tap. Grey out options that don't apply, for example "Auto" while the fan is off.
- **Confirm** anything that's hard to undo, like locks, garage doors and alarms. Better still, leave those off a wall dashboard.

## Status and errors

- Each tile has three looks: live, stale (last value plus "5 min ago"), and unavailable.
- A small global status pill ("● Ready", "● Offline") helps the user tell a network problem from a device problem.
- Never let one tile's error stop the others. Use one request and one handler per tile.

## Media tiles

- Fetch artwork through the server with a cache key (`/api/artwork?k=<hash>`), so the device downloads it only when it changes.
- Ask the server to resize or cap artwork. A 1.5 MB cover image is slow and memory-hungry on an old device.
- Show artist · album on one line and truncate titles to two lines.
