# SlothClash Wiki

> 🌐 **English** · [Русский](Home-ru) · [中文](Home-zh)

**SlothClash** is a desktop client for the Clash.Meta / [Mihomo](https://github.com/MetaCubeX/mihomo) proxy core — for **Windows, macOS and Linux**. It's a redesigned fork of clash-verge-rev focused on a clean UI, reliable subscriptions, and rock-solid TUN networking.

---

## 📖 For users

New to SlothClash? Start here.

- **[Getting Started](Getting-Started)** — install (Windows / macOS / Linux), import your subscription, connect
- **[Profiles & Nodes](Profiles-and-Nodes)** — manage subscriptions, pick servers, Rule vs Global
- **[Routing & Rules](Routing-and-Rules)** — how traffic is routed and how to customise it
- **[Settings](Settings)** — theme, TUN mode & stack, DNS, autostart, auto-connect
- **[Deep Links](Deep-Links)** — import a subscription via `slothclash://` links
- **[Desync](Desync)** — unblock YouTube, Discord and your sites without a VPN, alone or mixed into your subscription
- **[Encrypted Subscriptions](Encrypted-Subscriptions)** — age-encrypted configs, one-link key delivery
- **[Troubleshooting](Troubleshooting)** — TUN, DNS/IPv6, the helper service, and common situations

## 📺 Companion / remote control

Drive SlothClash (or ClashFest on a TV) running on **another device** from your desktop, over your local network — turn its VPN on/off, push a subscription, see its status.

- **[Remote Control & Companion](Companion-Remote)** — pairing by PIN, controlling an agent

## 🏢 For operators

- **[Branding](Branding)** — your name, logo, colours and links via subscription headers
- **[Subscription Headers](Subscription-Headers)** — what the client sends, which response headers it reads, Desync control

---

## How it works

SlothClash bundles the Mihomo core and runs it through a small **helper service** that handles the privileged parts (creating the TUN adapter, routing). Your traffic can be routed two ways:

- **TUN mode** — a virtual network adapter captures **all** system traffic; works for every app, no per-app setup.
- **System-proxy mode** — SlothClash sets the OS proxy to its local mixed port; lighter, but only apps that honour the system proxy are covered.

> SlothClash is built on the [Mihomo](https://github.com/MetaCubeX/mihomo) core. Downloads and the release feed live on the [downloads page](https://nemu-x.github.io/SlothClash/); source and issues are on [GitHub](https://github.com/Nemu-x/SlothClash).
