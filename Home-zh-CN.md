# NetMedic 简体中文 Wiki

> Language: 简体中文 | [English](Home-en)

NetMedic 是一个跨平台 DNS 与网络连通性诊断/修复工具，重点处理软路由、跨区域出口、DNS 污染、DNS 劫持、DoH 和分流解析带来的实际问题。Windows 目前具备完整修复后端；macOS / Linux 已支持纯 Python 包安装和运行时预览，DNS 写入后端正在推进。

当前版本：`1.0.1b1` / `1.0.1 preview beta1`  
许可：MIT  
主仓库：[Birditch/NetMedic](https://github.com/Birditch/NetMedic)

## 这个项目解决什么

典型场景是 Windows 电脑处在软路由、旁路由、VPN、跨区域出口或复杂家庭网络后面。大部分网络功能看起来正常，但会出现这些细碎问题：

- 海外网页偶发卡顿，刷新后又恢复。
- 第三方登录、地区敏感服务、视频或账号系统识别到错误区域。
- 国内服务被解析到海外边缘节点，访问变慢或触发风控。
- 手动修改 Windows DNS 后没有效果，因为 UDP/53 被路由器或网关接管。
- 想启用 Windows 11 原生 DoH，但不知道哪些提供商快、干净、适合当前出口。

NetMedic 的目标不是替你“猜一个 DNS”，而是先测出问题在哪，再给出可回滚的修复路径。

## 核心能力

| 能力 | 说明 |
|---|---|
| 交互式启动器 | 首次运行选择语言和国家/地区，之后进入带说明的数字菜单 |
| 依赖自动 bootstrap | 缺少运行依赖时提示安装并重启脚本 |
| 网络体检 | 活动网卡、国内/境外连通性、MTU、DNS 速度、污染检测 |
| DNS 污染检测 | 使用毒池 IP 和异常低延迟等信号判断 UDP/53 风险 |
| DoH 真实测速 | 通过 HTTPS:443 测试 DoH 提供商，绕开 53 端口干扰 |
| Top 5 选择 | 从最快且干净的 DoH 候选中交互选择 |
| NRPT 分流 | 国内/地区敏感命名空间走国内 DNS，其他域名走主 DoH |
| IPv6 感知 | 检测 IPv6 连通性后再决定是否注册 IPv6 DoH IP |
| 备份与还原 | 修改前备份，`restore` 一键回滚 |
| hosts 修复 | 检测重复、黑洞、格式错误条目，不破坏其他工具的标记块 |
| 多语言 UI | 简体中文、繁體中文、English、日本語、한국어、Русский |

## 平台状态

| 平台 | 状态 |
|---|---|
| Windows 10 / 11 | 完整诊断与修复支持；Windows 11 支持系统级 DoH 配置 |
| macOS 12+ | 纯 Python 包安装/运行时预览；DNS 修改后端进行中 |
| Linux | 纯 Python 包安装/运行时预览；resolver 后端进行中 |

跨平台抽象已经在 `netmedic/platform_adapter.py` 中预留。后端计划见 [[路线图|Roadmap]]。

## 推荐阅读顺序

1. [[快速开始|Getting-Started]]
2. [[安装指南|Installation]]
3. [[命令参考|Commands]]
4. [[DNS 与 DoH 原理|DNS-and-DoH-Concepts]]
5. [[故障排查|Troubleshooting]]
6. [[配置、备份与状态目录|Configuration-and-State]]
7. [[贡献指南|Contributing]]
8. [[路线图|Roadmap]]
9. [[FAQ|FAQ]]

## 最短使用路径

```powershell
git clone https://github.com/Birditch/NetMedic.git
cd NetMedic
python run.py
```

第一次运行会检查依赖、询问语言和国家/地区，然后进入交互菜单。只做诊断不需要管理员；要写系统 DNS、NRPT、hosts 或还原配置，需要用管理员权限启动 PowerShell。

## 安全边界

NetMedic 会在修改 DNS 前做备份。需要回滚时运行：

```powershell
python run.py restore
```

NetMedic 不会静默上传遥测。未来如果加入测速/污染数据提交，也只会是明确的 opt-in 流程。

## Wiki 标签之前为什么没有

公开仓库支持 Wiki，但仓库设置里可以关闭。这个仓库之前的 GitHub API 状态是：

```json
{
  "visibility": "public",
  "has_wiki": false
}
```

也就是说问题不是公开仓库不支持，而是仓库设置里的 Wiki 功能被关闭了。现在已经打开。
