# 快速开始

> 🌐 [English](Getting-Started) · [Русский](Getting-Started-ru) · **中文**

## 安装

从[下载页](https://nemu-x.github.io/SlothClash/)或 [Releases](https://github.com/Nemu-x/SlothClash/releases) 页面获取最新版本。

### Windows
- 下载**安装程序** — 几乎所有电脑用 `x64`，`ARM64` 仅用于 Snapdragon / Surface Pro X。
- 运行它。首次启动时 SlothClash 会安装一个小型**辅助服务**（TUN 所需）——请同意 UAC 提示。
- 如果 Windows 提示需要 **Visual C++ 运行库**，请允许安装。

### macOS
- 下载 `.dmg` — **Apple Silicon** 用于 M1/M2/M3/M4 的 Mac，**Intel** 用于 2019 年及更早的 Mac。
- 将 SlothClash 拖入「应用程序」并启动。

### Linux
按你的发行版选择（amd64 或 arm64）：

| 方式 | 命令 |
|---|---|
| **Arch (AUR)** | `yay -S sloth-clash-bin` |
| **Debian / Ubuntu** | 添加 apt 仓库（见[下载页](https://nemu-x.github.io/SlothClash/)），然后 `sudo apt install sloth-clash` |
| **Fedora / openSUSE** | 添加 dnf 仓库，然后 `sudo dnf install sloth-clash` |
| **AppImage** | 下载、`chmod +x`、运行 |
| **`.deb` / `.rpm`** | 下载并用包管理器安装 |

## 添加订阅

大多数人使用来自服务商的**订阅 URL** 连接。

1. 打开**配置文件**界面。
2. 点击 **＋ 添加 / 导入**。
3. 粘贴订阅 **URL** 并确认。SlothClash 会下载配置并作为一个配置文件导入。
   - 也可以**从文件导入**（`.yaml` 配置），或粘贴**分享链接**（`vless://`、`vmess://`、`ss://`、`trojan://`、`hysteria2://`、`tuic://`）。
4. 点击新配置文件将其设为**激活**。

> 订阅会按自身的间隔自动更新。你也可以随时手动刷新配置文件。

## 连接

1. 选择流量走法（见 **[设置](Settings-zh)**）：
   - **TUN 模式**（推荐）——捕获全部系统流量。
   - **系统代理模式**——更轻量，仅覆盖支持代理的应用。
2. 点击**连接**开关。
3. 首次 TUN 连接时辅助服务会启动虚拟适配器——请同意任何提示。
4. 状态显示**已连接**。流量现在通过你的激活配置文件路由。

要断开，再次切换开关即可。

## 界面速览

| 界面 | 显示内容 |
|---|---|
| **主页 / 仪表盘** | 连接开关、实时 ↓/↑ 速度、激活配置文件、当前节点 |
| **代理** | 分组与节点——选择服务器、测延迟 |
| **连接** | 实时连接及其**出口节点**和**国家旗帜** |
| **配置文件** | 你的订阅——添加、更新、激活 |
| **设置** | 模式、TUN 栈、DNS、开机自启、主题 |

## 下一步

- **[配置文件与节点](Profiles-and-Nodes-zh)** — 管理订阅、选择服务器
- **[路由与规则](Routing-and-Rules-zh)** — 决定什么走代理
- **[设置](Settings-zh)** — TUN 模式与栈、DNS、开机自启
