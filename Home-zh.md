# SlothClash Wiki

> 🌐 [English](Home) · [Русский](Home-ru) · **中文**

**SlothClash** 是面向 **Windows、macOS 和 Linux** 的 Clash.Meta / [Mihomo](https://github.com/MetaCubeX/mihomo) 代理内核桌面客户端。它是 clash-verge-rev 的重新设计分支，专注于简洁界面、可靠订阅以及稳定的 TUN 网络。

---

## 📖 面向用户

初次使用 SlothClash？从这里开始。

- **[快速开始](Getting-Started-zh)** — 安装（Windows / macOS / Linux）、导入订阅、连接
- **[配置文件与节点](Profiles-and-Nodes-zh)** — 管理订阅、选择服务器、Rule 与 Global
- **[路由与规则](Routing-and-Rules-zh)** — 流量如何被路由，以及如何自定义
- **[设置](Settings-zh)** — 主题、TUN 模式与栈、DNS、开机自启、自动连接
- **[深度链接](Deep-Links-zh)** — 通过 `slothclash://` 链接导入订阅
- **[Desync](Desync-zh)** — 无需 VPN 解锁 YouTube、Discord 和你的网站，可单独使用或混入订阅
- **[加密订阅](Encrypted-Subscriptions-zh)** — age 加密配置、单链接交付密钥
- **[故障排除](Troubleshooting-zh)** — TUN、DNS/IPv6、辅助服务与常见情况

## 📺 Companion / 远程控制

在**局域网内**从桌面端控制运行在**另一台设备**上的 SlothClash（或电视上的 ClashFest）——开关其 VPN、推送订阅、查看状态。

- **[远程控制与 Companion](Companion-Remote-zh)** — 通过 PIN 配对、控制代理端

## 🏢 面向运营方

- **[品牌定制](Branding-zh)** — 通过订阅头展示你的名称、标志、颜色和链接
- **[订阅头](Subscription-Headers-zh)** — 客户端发送的内容、读取的响应头、Desync 控制

---

## 工作原理

SlothClash 内置 Mihomo 内核，并通过一个小型**辅助服务**运行它，由该服务处理特权部分（创建 TUN 适配器、路由）。流量可以有两种走法：

- **TUN 模式** — 虚拟网卡捕获**全部**系统流量；对所有应用生效，无需逐应用设置。
- **系统代理模式** — SlothClash 将系统代理设置为本地 mixed 端口；更轻量，但仅覆盖遵循系统代理的应用。

> SlothClash 基于 [Mihomo](https://github.com/MetaCubeX/mihomo) 内核。下载与发布动态见[下载页](https://nemu-x.github.io/SlothClash/)；源码与 issue 在 [GitHub](https://github.com/Nemu-x/SlothClash)。
