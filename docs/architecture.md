# Architecture

```
 old iPhone / iPad                 your server                     data sources
 ┌──────────────┐  HTTP, LAN   ┌──────────────────┐   HTTPS   ┌──────────────────┐
 │ static page  │ ───────────▶ │ small proxy      │ ────────▶ │ Home Assistant   │
 │ (ES5, XHR)   │  /api/...    │ - holds secrets  │           │ weather API      │
 │              │ ◀─────────── │ - trims replies  │ ◀──────── │ calendar (ICS)   │
 └──────────────┘  small JSON  │ - allow-list     │           │ ...              │
                               │ - caches         │           └──────────────────┘
                               └──────────────────┘
```

## Why the server is not optional

- **Secrets.** Anything in the page can be read by anyone who can load the page. Tokens live only in the server's environment.
- **Old TLS and CORS.** The old device only talks to your server. Your server handles modern HTTPS, redirects and authentication with the upstream services.
- **Less work for the device.** The server turns a 200 KB calendar feed or a full Home Assistant state into the few fields the page shows. Parsing ICS, expanding recurring events and resizing images all happen server-side.
- **One place to fix things.** When an upstream API changes, you change the server, and the cached page on the device doesn't matter.

Any small server works: Node with no dependencies, Python standard library, Go. Keep it small enough to read in one sitting.

## Endpoints

- **Reads:** `GET /api/<thing>` returns only the fields the page shows. For example `{state, brightness_pct}` for a light, never the full attributes object (attributes can include addresses, tokens embedded in URLs, and other people's names).
- **Actions:** `POST /api/command` with `{action, value}`, where `action` comes from a fixed list and `value` is range-checked. The server maps each action to exactly one upstream call. Reject everything else with 400.
- **Images** (album art, cameras, maps): proxy them through the server. Check the content type, cap the size, and key them by a hash so the device can cache them.
- **Same origin.** Serve the page and `/api` from the same host and port, and you never have to deal with CORS on the old device.

## Polling and caching

- Poll each tile at a rate that matches how fast it changes: media every 5 s, lights and climate every 5–60 s, weather every 15 min, a calendar every 15 min.
- Cache upstream replies on the server, so ten polls a minute don't become ten upstream calls a minute. Serve the cached value with its age when the upstream fails.
- Set a timeout on every request, both server→upstream and page→server. A hung request must not freeze a tile.
- After a control action, hold the optimistic value for a few seconds before the next poll can overwrite it, otherwise the UI flickers back.
- Timers stop while the screen is off. On `visibilitychange` or `pageshow`, refresh everything at once.

## Home Assistant specifics

- Use a long-lived access token **on the server only**. Ideally create a dedicated HA user for the dashboard, so its access can be limited and revoked on its own.
- Read state through `GET /api/states/<entity_id>`. Call services with `POST /api/services/<domain>/<service>` and a body you build on the server.
- Put the entity IDs in a server-side config. Don't let the page pick them.
- HA can be wrong about a device's state; some integrations report `off` while a device is still playing. If the user sees that, a small read-only side service can fill the gap. Keep it read-only and keep its credentials on the server.

## Hosting

Choose based on what the dashboard **can do**:

| Dashboard can... | Recommended hosting |
|---|---|
| Only show public data (weather, clock, public transit) | Anywhere: home server, VPS, an agent platform's built-in hosting |
| Show private data (calendar, home state) | Home server or VPS with authentication in front, or a private network (Tailscale, WireGuard) |
| Control devices (lights, locks, climate, media) | **Home network only**, or a private network. Never a public URL without strong authentication |

Things to check before hosting on a VPS or an AI agent platform's built-in hosting:

- **Can it reach your data?** A cloud host can't reach a Home Assistant that is only on your LAN. Making HA reachable from the internet so a cloud dashboard can call it gives you a much bigger exposure than the dashboard itself.
- **Can the old device load it?** Many platforms force TLS 1.3, HSTS, or new certificate chains. Check the platform against [the TLS notes](safari-support.md#networking-and-tls) for your device's iOS version before you commit.
- **Where do the secrets go?** The platform needs proper server-side secret storage. A secret pasted into page code or a public repo is leaked.
- **Does it stay up?** Some included hosting sleeps when idle or limits always-on processes. A dashboard polls all day.

The usual home setup is a small always-on machine (Raspberry Pi, NAS container, mini PC) on the same network as the device, serving plain HTTP on a fixed LAN address. The device points at `http://<server-ip>:<port>/`.

## Repository hygiene (if you publish your own dashboard)

Before you publish, remove from the code **and from the commit history**:

- LAN addresses
- entity IDs
- room and device names
- calendar URLs
- tokens
- anything that describes your household
