# 路由与规则

> 🌐 [English](Routing-and-Rules) · [Русский](Routing-and-Rules-ru) · **中文**

在 **Rule** 模式下，SlothClash 会根据配置中的**规则**，为每个连接决定走代理、直连还是拒绝。

## 路由如何工作

对每个连接，内核自上而下遍历规则列表并应用**首个匹配**。规则可基于：

- **域名** — `DOMAIN`、`DOMAIN-SUFFIX`、`DOMAIN-KEYWORD`
- **IP** — `IP-CIDR`、`GEOIP`（国家）
- **规则集 / 提供者** — 大型托管列表（`RULE-SET`、`geosite`、`.mrs`）
- **进程 / 应用**、**端口**、**网络**（tcp / udp）

每条规则指向一个**策略**：代理分组、`DIRECT` 或 `REJECT`。

## 查看规则

**规则**视图显示内核正在使用的、有序的有效列表，以及配置引用的**规则提供者**（托管规则集）和 `GEOIP` / `geosite` 规则背后的 **Geo 数据库**（GeoIP / Geosite）。

大多数订阅都自带完整、精心整理的规则集——通常无需改动。

## Geo 数据库

`GEOIP` 与 `geosite` 规则依赖数据文件。SlothClash 会保存并可刷新它们；若某个国家规则在很久之后表现异常，请更新 geo 数据。

## 高级规则类型

支持 Mihomo 的完整规则语法，包括逻辑规则（`AND` / `OR` / `NOT`）、`PROCESS-NAME`、`PROCESS-NAME-REGEX`、端口与协议匹配，以及 `RULE-SET`（`.mrs`）提供者。`MATCH` 是最终的兜底规则。

> 若订阅通过**代理**拉取规则提供者（rule-provider 上的 `proxy:`），当该节点不可用时这些列表无法加载——内核已连接，但 Rule 模式无内容可匹配。见[故障排除](Troubleshooting-zh)。

## 相关

- [配置文件与节点](Profiles-and-Nodes-zh) — Rule 与 Global 模式
- [设置](Settings-zh) — DNS、TUN 栈
