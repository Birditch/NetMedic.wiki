# 路线图

> Language: 简体中文 | [English](Roadmap-en)

这一页是 `ROADMAP.md` 的 wiki 摘要，记录已经规划但尚未完成的大块工作。

## 跨平台支持

当前运行时主支持平台是 Windows。跨平台抽象已经预留。

### macOS 后端

计划项：

- 用 `scutil --dns` 和 `networksetup -listallnetworkservices` 发现接口。
- 用 `networksetup -setdnsservers` 应用或重置 DNS。
- 用 `dscacheutil -flushcache` 和 `killall -HUP mDNSResponder` 刷新 DNS。
- 复用 hosts 修复逻辑处理 `/etc/hosts`。
- 没有 NRPT 等价物时，考虑用 `/etc/resolver/<domain>` 做分流。

### Linux 后端

计划项：

- 检测 resolver 栈：systemd-resolved、NetworkManager、普通 `/etc/resolv.conf`。
- 用 `resolvectl` 或 `nmcli` 应用 DNS。
- 用 `resolvectl flush-caches` 或服务重启刷新缓存。
- 支持 `/etc/hosts`。
- 使用 systemd-resolved per-link DNS 做分流。

## 更完整的网络快照

计划新增 `network_snapshot()`：

- 所有网卡，不只默认路由。
- MAC 地址、链路速度。
- DHCP 服务器、租约时间。
- DNS suffix、NetBIOS over TCP/IP。
- IPv6 前缀、临时地址、scope ID。
- 路由表摘要。
- VPN 隧道检测。

未来会有 `status --verbose` 或等价菜单项展示这些信息。

## DNS scope 与 IPv6

已完成：

- 三档 scope：`country`、`country+majors`、`all`。
- IPv6 可用时询问是否注册 IPv6 DoH。

计划：

- 根据出口 ASN 推荐区域 preset。
- 支持用户自定义 provider 文件：`~/.netmedic/providers.json`。

## 本地化

已完成：

- EN、zh-CN 的菜单、标签、wizard、scope key。

计划：

- 补齐 zh-TW、ja、ko、ru 的新 scope / IPv6 文案。
- 翻译 provider notes。
- 增加 `pt-BR`、`de`、`fr`、`es`、`vi` locale stub。

## 诊断深度

计划：

- DNSSEC validation check。
- ECS opt-out 检测。
- DoT 支持。
- 本地 DoH proxy 模式。

## 遥测政策

NetMedic 不会默认 call home。

未来如果支持匿名测速/污染数据提交，也会是明确 opt-in，并且每次提交前都需要用户确认。
