# Subscription headers (for operators)

> 🌐 **English** · [Русский](Subscription-Headers-ru) · [中文](Subscription-Headers-zh)

Everything SlothClash **sends** with a subscription request, and every **response header** it reads. Response headers are read off the same request that downloads the config — no extra traffic.

---

## 📤 What the client sends

| Header | Value |
|---|---|
| `User-Agent` | `clash.meta/v<core> SlothClash/<app> (<features>)`, e.g. `clash.meta/v1.19.33 SlothClash/0.10.0 (xdrive; chain; mldsa65; pin-list; ech-xray; desync; desync-udp; desync-auto; desync-outbound; transfer-test)` |
| `x-hwid` | Stable device ID. Sent unless the user turned off **Settings → Send HWID with subscription requests** |
| `x-device-os` | `windows`, `darwin` or `linux` |
| `x-ver-os` | OS version |
| `x-device-model` | Device model, when known |
| `x-app-version` | SlothClash version |

- **Keep the `clash.meta/` prefix in mind**: panels such as Marzban and Remnawave pick the Clash-Meta output by it. The version after it is the **real** bundled core, so panels can serve protocols that core supports.
- **Feature tokens** in parentheses name what the bundled core adds over stock mihomo (`xdrive`, `chain`, `mldsa65`, `pin-list`, `ech-xray`, `desync`, `desync-udp`, `desync-auto`, `desync-outbound`, `transfer-test`). Serve a feature only when its token is present.
- If the first request is rejected, the import dialog retries with a few legacy client names for panels that allowlist them.

## 📥 Standard response headers

| Header | Effect |
|---|---|
| `Profile-Title` | Default profile name (plain or `base64:`-encoded) |
| `Subscription-Userinfo` | Traffic used / total and expiry, shown on the profile |
| `Support-Url` (also `Support`, `Profile-Web-Page`, `Web-Page`, `Website`) | Support link on the profile |
| `Announcement` (also `Announce`, `Profile-Announce`, `X-Announcement`) | Short notice shown on the profile |

## 🎨 Branding — `X-Brand-Desktop-*`

Your name, logo, colours and links in the app. Gated by `X-Brand-Desktop-Enabled: true`, HTTPS only. Full reference: **[Branding](Branding)**. Branding never affects connections.

## 🧩 Desync — `X-Desync-Desktop-Mode` *(0.10.0+)*

[Desync](Desync) can be mixed into your subscription **only by the user** (a checkbox when adding the subscription, or the switch in Settings). It sends YouTube, Discord and the user's chosen sites around your servers and falls back to your rules where it does not work. If that is wrong for your service, you can switch it off or forbid it — you **cannot** switch it on.

```
X-Desync-Desktop-Mode: off
X-Desync-Desktop-Mode: deny
```

| Value | What happens |
|---|---|
| `off` | When the value **changes** to `off`, Desync is switched off on that subscription's profile. The user may switch it on again; sending the same `off` again does nothing |
| `deny` | Desync is off and **cannot be enabled** for that subscription. The add dialog keeps the box unticked; the switch shows *Disabled by your provider* |
| *(absent)* | No effect. Removing the header lifts a previous `deny` (Desync stays off until the user enables it) |

Rules:

- **HTTPS only.** Ignored on `http://` subscriptions.
- **Case-insensitive.** Any other value, including `on`, is ignored.
- **Applied on change.** The client remembers the last value per profile and acts only when it changes, so a user's own choice is not overridden on every update.
- Applied on the next subscription update; when it switches Desync off on the active profile, the running configuration is reloaded at once.
- Desktop only. Android clients use their own namespace, if any.
