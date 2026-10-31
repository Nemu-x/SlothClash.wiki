# Desync

> 🌐 **English** · [Русский](Desync-ru) · [中文](Desync-zh)

**Desync** makes YouTube, Discord and the sites you choose work on networks that block them by inspecting the TLS handshake — **without sending that traffic through a VPN**. The connection still goes directly to the real server; SlothClash only changes how its first packets look (record and write splits, low-TTL decoys and similar tricks), so the DPI box cannot match it.

It finds a working strategy by itself: each service is tested in the background, the first strategy that passes is applied and remembered for this network, and it is checked again periodically.

> 🧪 **Experimental.** Desync is new: it may not work on every network, and its options can still change between releases. The app marks it *Experimental* next to the Desync title.

> Desync cannot help when a server's **IP address** is blocked, or when the network freezes connections to a whole hosting range. Then no strategy passes and SlothClash says so honestly instead of pretending it works.

---

## Two ways to use it

### 1. Without a VPN — the Desync-only profile

No subscription? On an empty Home choose **Unblock YouTube & Discord without VPN** (or **Profiles → Add → Desync only (no VPN)**). Pick the services and sites, press **Create profile**. Everything Desync covers goes through it; everything else connects directly.

### 2. With your subscription — mixed in, by your choice

Desync can run **in front of** your subscription: its services go around the VPN, and whatever Desync cannot fix **falls back to your subscription's rules** (the status reads *Through VPN (Desync didn't work here)*).

This changes how those services leave your machine, so it is **never turned on for you**:

- **When adding a subscription** *(0.10.0+)*, tick **Connect Desync to this subscription**. It is unchecked every time. Ticked, the profile starts with Desync on — using the selection of your Desync-only profile if you have one, otherwise YouTube and Discord. Not sure? Leave it unticked.
- **Any time later**, open **Settings → Desync** with that profile active and use the **Enable Desync** switch.

Desync settings belong to each profile: turning it off on one profile leaves the others alone.

> **Your provider may disable it.** A subscription provider can switch Desync off for its subscription, or forbid it. Then the box in the add dialog stays unticked and the switch shows *Disabled by your provider*. See [Subscription Headers](Subscription-Headers).

---

## What it covers

- **YouTube** and **Discord** (Discord web and voice; voice needs Windows and TUN mode).
- **Popular services** — Facebook, Instagram, X: curated domain lists including their CDNs, so pictures and video load too.
- **My rules** — your own sites (`example.org` and its subdomains), exact domains, or apps by process name. Each rule says where it goes: **Desync**, **Direct**, or **VPN** (VPN only on a subscription profile).

## Statuses you may see

| Status | Meaning |
|---|---|
| HTTPS available | The service passed two independent rounds of checks |
| Through VPN (Desync didn't work here) | No strategy worked; the service follows your subscription |
| No working strategy | Desync-only profile: nothing worked yet; it keeps retrying in the background |
| Disabled by your provider | The subscription's provider does not allow Desync |

**Copy diagnostics** in the Desync window copies an anonymised report (no URLs, names, IPs) — attach it when you report a problem.

## Tips

- Connect in **Rule** mode: Desync routes are rules.
- A site that loads its pictures from another domain needs that domain too — add it as its own rule, or use a popular service.
- If a service stops working after a network change, press **Check again**.
