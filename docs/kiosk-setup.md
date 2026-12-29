# Setting up the device as a kiosk

## Home Screen web app

1. Open the dashboard in Safari and tap Share > **Add to Home Screen**.
2. Launch it from the new icon. With these tags, it opens without Safari's toolbars:

```html
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="Kitchen">
<link rel="apple-touch-icon" href="/icon-180.png">
```

Notes:

- A Home Screen app keeps its own cache and its own `localStorage`, separate from Safari's. If an update doesn't show, close the app from the app switcher and open it again. As a last resort, delete and re-add the icon.
- Send `Cache-Control: no-cache` on the HTML so updates arrive on the next launch.
- With `black-translucent`, the page sits under the status bar. Pad the top by 20 px, or by `env(safe-area-inset-top)` on iOS 11.2+.

## Keep it on screen

- **Settings > Display & Brightness > Auto-Lock > Never.**
- **Guided Access** (Settings > Accessibility > Guided Access, or General > Accessibility on older iOS). Triple-click the Home button to lock the device into the dashboard. It blocks the Home button and notifications. In Guided Access, set its own display auto-lock to Never too.
- Turn off notifications and sounds, or use Do Not Disturb, so banners don't cover the page.
- Turn off automatic updates if the device can still update. A surprise update can change the Safari level you built for.

## Power

- An old battery on charge around the clock can swell. Check the device now and then for a lifting screen.
- Newer iOS versions have Optimized Battery Charging. Old ones don't.
- Options: a smart plug that charges for a few hours a day (an automation in the home system), or a battery replacement before you mount it for good.
- Some people remove the battery and run the device from a regulated supply. That's hardware modification; mention it, don't recommend it.

## Network

- Give the server a fixed LAN address, either a DHCP reservation or a local DNS name the device can resolve.
- Old devices may not support WPA3. Make sure the Wi-Fi network still offers WPA2.

## Certificates

- **iOS 9 and older:** use plain HTTP on the LAN. Most current public certificates (Let's Encrypt included) don't chain to a root these devices trust.
- **iOS 10–12:** HTTPS usually works, but test with the exact certificate chain you'll use. Some newer roots and chains aren't trusted.
- **Your own CA:** you can install its root as a profile (Settings > General > Profiles). On iOS 10.3+, also enable it under Settings > General > About > Certificate Trust Settings.
- If it must be reachable from outside the home, put it behind a private network (Tailscale, WireGuard) rather than a public HTTPS URL the old device can't verify.
