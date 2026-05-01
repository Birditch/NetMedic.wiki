# 故障排查

> Language: 简体中文 | [English](Troubleshooting-en)

## 提示需要管理员权限

这些操作会改系统 DNS、NRPT 或 hosts，需要管理员 PowerShell：

- `apply`
- `restore`
- `force-doh`
- hosts 修复相关菜单项

处理方式：关闭当前终端，右键 PowerShell，选择“以管理员身份运行”，再执行命令。

## `recommend` 提示境外 DNS 都小于 5ms

这通常表示 UDP/53 查询被本地网络、软路由、旁路由、DNS 缓存或运营商网关拦截。

可选处理：

1. 到软路由后台关闭强制 DNS 劫持。
2. 在软路由 DNS 服务里正确配置分流。
3. 在 Windows 11 上使用：

   ```powershell
   python run.py force-doh
   ```

4. 如果你确实信任软路由的 DNS 策略，也可以不让 NetMedic 修改系统 DNS。

## `force-doh` 提示当前系统不支持 DoH cmdlets

Windows 11 才支持 NetMedic 使用的原生 DoH 配置路径。Windows 10 可以跑诊断，但系统级 DoH 写入能力有限。

可选处理：

- 升级到 Windows 11。
- 在路由器或本地 DNS 代理里配置 DoH。
- 只使用 `check`、`recommend`、`bench-doh` 做诊断。

## 找不到活动网卡

可能原因：

- 当前没有默认路由。
- 网络适配器处于禁用状态。
- VPN 或虚拟网卡改变了默认路由。

建议先确认 Windows 网络设置，然后运行：

```powershell
python run.py status
```

## 应用后网络变差

先还原：

```powershell
python run.py restore
```

然后重新诊断：

```powershell
python run.py check
python run.py recommend
```

如果你使用软路由，重点看是否存在 53 端口劫持。若存在，优先处理路由器侧策略，或使用 `force-doh`。

## IPv6 后访问异常

如果网络环境的 IPv6 不稳定，可以跳过 IPv6 DoH：

```powershell
python run.py force-doh --no-ipv6
```

## 想看完整 NRPT 明细

默认 `status` 会按策略摘要显示。完整列表用：

```powershell
python run.py status --verbose
```

## DNS 缓存导致结果看起来没变化

刷新缓存：

```powershell
python run.py flush
```

如果刚改过系统 DNS，也建议重启浏览器，或清理浏览器自己的 DNS / socket 缓存。
