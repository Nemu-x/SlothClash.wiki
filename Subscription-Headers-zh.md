# 订阅头（面向运营方）

> 🌐 [English](Subscription-Headers) · [Русский](Subscription-Headers-ru) · **中文**

SlothClash 在订阅请求中**发送**的全部内容，以及它读取的所有**响应头**。响应头取自下载配置的同一请求 —— 不产生额外流量。

---

## 📤 客户端发送的内容

| 请求头 | 值 |
|---|---|
| `User-Agent` | `clash.meta/v<内核> SlothClash/<版本> (<功能>)`，例如 `clash.meta/v1.19.33 SlothClash/0.10.0 (xdrive; chain; mldsa65; pin-list; ech-xray; desync; desync-udp; desync-auto; desync-outbound; transfer-test)` |
| `x-hwid` | 稳定的设备 ID。除非用户关闭了 **设置 → 在订阅请求中携带 HWID**，否则发送 |
| `x-device-os` | `windows`、`darwin` 或 `linux` |
| `x-ver-os` | 系统版本 |
| `x-device-model` | 设备型号（已知时） |
| `x-app-version` | SlothClash 版本 |

- **注意 `clash.meta/` 前缀**：Marzban、Remnawave 等面板据此选择 Clash-Meta 输出格式。其后的版本号是**真实的**内置内核版本，便于面板下发该内核支持的协议。
- 括号中的**功能标记**表示内置内核相对原版 mihomo 的增强（`xdrive`、`chain`、`mldsa65`、`pin-list`、`ech-xray`、`desync`、`desync-udp`、`desync-auto`、`desync-outbound`、`transfer-test`）。仅在存在对应标记时下发该功能。
- 若首次请求被拒绝，导入对话框会用几个旧客户端名称重试，以兼容使用白名单的面板。

## 📥 标准响应头

| 响应头 | 作用 |
|---|---|
| `Profile-Title` | 默认配置名称（明文或 `base64:` 编码） |
| `Subscription-Userinfo` | 已用/总流量与到期时间，显示在配置上 |
| `Support-Url`（亦可 `Support`、`Profile-Web-Page`、`Web-Page`、`Website`） | 配置上的支持链接 |
| `Announcement`（亦可 `Announce`、`Profile-Announce`、`X-Announcement`） | 配置上的简短公告 |

## 🎨 品牌定制 —— `X-Brand-Desktop-*`

在应用中显示你的名称、标志、颜色和链接。由 `X-Brand-Desktop-Enabled: true` 开启，仅限 HTTPS。完整说明：**[品牌定制](Branding-zh)**。品牌定制绝不影响连接。

## 🧩 Desync —— `X-Desync-Desktop-Mode` *（0.10.0+）*

[Desync](Desync-zh) **只能由用户本人**混入你的订阅（添加订阅时的复选框，或设置中的开关）。它让 YouTube、Discord 及用户选择的网站绕过你的服务器，并在无效时回退到你的规则。如果这不适合你的服务，你可以关闭或禁止它 —— **但不能开启它**。

```
X-Desync-Desktop-Mode: off
X-Desync-Desktop-Mode: deny
```

| 值 | 效果 |
|---|---|
| `off` | 当值**变为** `off` 时，关闭该订阅配置上的 Desync。用户可以再次开启；重复发送相同的 `off` 不起作用 |
| `deny` | Desync 关闭且该订阅**无法开启**。添加对话框中的复选框保持未勾选；开关显示 *已被服务商禁用* |
| *（无此头）* | 无影响。移除该头会解除之前的 `deny`（Desync 保持关闭，直到用户开启） |

规则：

- **仅限 HTTPS。** `http://` 订阅上忽略。
- **不区分大小写。** 其他任何值（包括 `on`）都会被忽略。
- **变化时生效。** 客户端按配置记住上次的值，仅在其变化时执行，因此不会在每次更新时覆盖用户的选择。
- 在下次订阅更新时应用；若关闭了当前激活配置的 Desync，运行中的配置会立即重载。
- 仅限桌面端。Android 客户端如有则使用各自的命名空间。
