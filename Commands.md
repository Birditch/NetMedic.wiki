# 命令参考

> Language: 简体中文 | [English](Commands-en)

NetMedic 有两种入口：

- 交互菜单：`python run.py`
- 直接 CLI：`python run.py <command>`

安装成包后，`netmedic` 和 `nm` 等价：

```bash
netmedic check
nm check
```

## 全局选项

```powershell
python run.py --lang zh-CN status
python run.py --lang ja check
```

`--lang` 会覆盖本次运行的 UI 语言。支持语言以 `netmedic/i18n.py` 的 `SUPPORTED` 列表为准。

## 诊断命令

| 命令 | 是否需要管理员 | 作用 |
|---|---:|---|
| `check` | 否 | 全面体检：网卡、连通性、DNS 速度、污染检测、MTU |
| `recommend` | 否 | 根据测速和污染检测推荐 DNS 策略，不改系统 |
| `bench-doh` | 否 | 只跑 DoH 真实测速和污染检测 |
| `status` | 否 | 查看当前活动网卡和 NRPT 规则 |

示例：

```powershell
python run.py check
python run.py check --skip-speed
python run.py check --skip-pollution
python run.py recommend
python run.py bench-doh
python run.py status
python run.py status --verbose
```

## 修改命令

| 命令 | 是否需要管理员 | 作用 |
|---|---:|---|
| `apply` | 是 | 应用推荐 DNS 配置，写入网卡 DNS 和 NRPT 分流 |
| `force-doh` | 是 | 测速后从 Top 5 中选择 DoH，并配置 Windows 原生 DoH |
| `restore` | 是 | 从最近备份还原 DNS 并清理 NetMedic 写入的 NRPT 规则 |
| `flush` | 通常否 | 刷新 DNS 缓存 |

示例：

```powershell
python run.py apply
python run.py apply --no-nrpt
python run.py apply --cn-dns 223.5.5.5,119.29.29.29 --intl-dns 1.1.1.1,8.8.8.8
python run.py force-doh
python run.py force-doh --scope country+majors
python run.py force-doh --no-ipv6
python run.py force-doh --no-nrpt
python run.py restore
python run.py flush
```

## `force-doh` 参数

| 参数 | 作用 |
|---|---|
| `--scope country` | 只测当前国家/地区候选 |
| `--scope country+majors` | 当前国家/地区加全球主流候选 |
| `--scope all` | 测全部候选 |
| `--intl-dns` | 手动指定主 DoH IP，逗号分隔 |
| `--cn-dns` | 手动指定国内分流 DoH IP，逗号分隔 |
| `--no-nrpt` | 不写 NRPT 分流规则 |
| `--no-ipv6` | 即使 IPv6 可用也跳过 IPv6 DoH |

## 推荐操作顺序

先诊断：

```powershell
python run.py check
python run.py recommend
```

再应用：

```powershell
python run.py force-doh
```

最后验证：

```powershell
python run.py status
```

需要撤销：

```powershell
python run.py restore
```
