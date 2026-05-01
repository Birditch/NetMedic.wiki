# DNS 与 DoH 原理

> Language: 简体中文 | [English](DNS-and-DoH-Concepts-en)

这一页解释 NetMedic 为什么要测 UDP DNS、DNS 污染、DoH 和 NRPT。

## UDP/53 DNS 污染

传统 DNS 查询通常走 UDP 53 端口。路径上的设备如果抢先返回伪造响应，系统就可能采用错误 IP。

典型表现：

- 海外网站解析到明显错误或不可达 IP。
- 延迟异常低，像是本地缓存或中间设备抢答。
- 同一个域名刷新几次结果变化明显。

NetMedic 会用已知毒池 IP 和异常低延迟等信号判断污染风险。

## 软路由 DNS 劫持

很多软路由、旁路由或网关会把所有 53 端口请求强制转到本地 DNS 服务。此时你在 Windows 上改 DNS，实际请求仍可能被路由器接管。

NetMedic 的一个关键启发是：如果大量境外 DNS 都在 5ms 以内返回，从物理距离上通常不合理，很可能是本地网络拦截或缓存。

遇到这种情况，单纯写 Windows DNS 不一定有效。更可靠的方案是：

- 在路由器上关闭强制 DNS 劫持。
- 或直接使用 Windows 11 原生 DoH，让查询走 HTTPS 443。
- 或把分流策略统一放在你信任的软路由 DNS 服务里。

## DoH

DoH 是 DNS over HTTPS。DNS 查询封装在 HTTPS 请求里，常见端口是 443。

优点：

- 绕过针对 UDP/53 的简单劫持。
- 可以直接测试真实 DoH 服务质量。
- Windows 11 支持原生 DoH 模板注册和加密 DNS。

NetMedic 的 `force-doh` 会：

1. 检测 Windows 是否支持 DoH cmdlets。
2. 对候选 DoH 提供商做 HTTPS 实测。
3. 过滤污染、超时和异常结果。
4. 让用户从 Top 5 中选择。
5. 注册 DoH 模板，设置网卡 DNS，并按需写 NRPT。

## NRPT

NRPT 是 Windows 的 Name Resolution Policy Table。它可以让特定命名空间使用指定 DNS。

NetMedic 用 NRPT 做智能分流：

- 国内或地区敏感域名走国内 DoH。
- 其他域名走主 DoH。

这样可以减少“国内服务被解析到海外边缘 IP”的情况，也能降低地区错配导致的慢访问或风控风险。

## Scope 选择

`force-doh --scope` 控制候选 DoH 范围：

| Scope | 含义 |
|---|---|
| `country` | 只测当前国家/地区相关候选 |
| `country+majors` | 当前国家/地区候选加全球主流候选 |
| `all` | 测全部候选 |

通常建议先用默认的 `country+majors`。如果你清楚自己的出口地区，可以在交互菜单中切换国家/地区，或用 `--scope` 显式控制。

## IPv6

NetMedic 会检测 IPv6 连通性。只有检测到 IPv6 可用，并且用户没有传 `--no-ipv6`，才会把候选提供商的 IPv6 DoH IP 纳入设置。

如果你的网络有“看起来有 IPv6 地址，但实际不可达”的问题，建议使用：

```powershell
python run.py force-doh --no-ipv6
```
