# 配置、备份与状态目录

> Language: 简体中文 | [English](Configuration-and-State-en)

NetMedic 会保存用户选择、DNS 备份和未来的日志数据。

## 当前状态目录

`1.0.1b1` 使用跨平台用户目录：

| 路径 | 内容 |
|---|---|
| `~/.netmedic/config.json` | 语言、国家/地区、scope、IPv6 偏好 |
| `~/.netmedic/backups/` | 每次应用前的 DNS 备份 |
| `~/.netmedic/logs/` | 预留给未来结构化日志 |

可以用环境变量改变根目录：

```powershell
$env:NETMEDIC_HOME = "D:\NetMedicState"
netmedic status
```

源码旧路径中可能还有：

| 路径 | 内容 |
|---|---|
| `.netmedic_config.json` | 旧版本地配置 |
| `backups/` | 旧版备份目录 |

## 备份策略

`apply` 和 `force-doh` 在改系统 DNS 前会调用备份逻辑，记录当前网卡 DNS 状态。

最新备份会用于：

```powershell
python run.py restore
```

`restore` 会：

1. 读取最近备份。
2. 恢复网卡 DNS。
3. 清理 NetMedic 写入的 NRPT 规则。
4. 刷新 DNS 缓存。

## 语言选择

语言选择优先级：

1. 命令行 `--lang`
2. 保存的配置
3. `NETMEDIC_LANG` 环境变量
4. 操作系统语言
5. `en` fallback

示例：

```powershell
python run.py --lang zh-CN check
python run.py --lang en status
python run.py --lang ja bench-doh
```

## 国家/地区与 scope

国家/地区会影响 DoH 候选过滤。scope 控制候选范围：

- `country`
- `country+majors`
- `all`

交互菜单可以修改默认国家/地区和 scope。直接 CLI 可以覆盖：

```powershell
python run.py force-doh --scope all
```

## 隐私与遥测

NetMedic 不会默认上传测速结果、污染结果或网络配置。

路线图中的公共数据提交会遵循两个原则：

- 用户明确选择。
- 每次提交前都清楚展示要提交的内容。
