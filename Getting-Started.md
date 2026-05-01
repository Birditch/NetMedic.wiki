# 快速开始

> Language: 简体中文 | [English](Getting-Started-en)

这一页给第一次使用 NetMedic 的用户一个最短路径。

## 环境要求

| 项目 | 要求 |
|---|---|
| 操作系统 | Windows 10 / 11 |
| Python | 3.10 或更新 |
| 终端 | PowerShell 推荐 |
| 权限 | 只诊断不需要管理员；修改 DNS、NRPT、hosts 或还原配置需要管理员 |

macOS / Linux 目前支持纯 Python 包安装和运行时预览，DNS 修改后端仍在推进中。

## 从源码运行

```powershell
git clone https://github.com/Birditch/NetMedic.git
cd NetMedic
python run.py
```

第一次运行时，NetMedic 会做三件事：

1. 检查 `dnspython`、`rich`、`typer`、`httpx`、`h2` 是否可导入。
2. 如果依赖缺失，提示安装并在安装后自动重启。
3. 询问 UI 语言和国家/地区，然后进入交互菜单。

## 交互模式

直接运行：

```powershell
python run.py
```

这会打开 Rich 渲染的数字菜单。菜单项会标注功能说明，以及是否需要管理员权限。

## 直接命令模式

如果你只想跑某个动作，可以直接调用子命令：

```powershell
python run.py status
python run.py check
python run.py recommend
python run.py force-doh
python run.py restore
```

安装成包后，也可以使用：

```powershell
netmedic status
nm status
```

`netmedic` 和 `nm` 是同一个 CLI 入口。

## 推荐的第一次排查流程

1. 普通 PowerShell：

   ```powershell
   python run.py check
   ```

2. 如果怀疑 UDP/53 被劫持：

   ```powershell
   python run.py recommend
   ```

3. 如果要强制切到 DoH，先用管理员权限打开 PowerShell：

   ```powershell
   python run.py force-doh
   ```

4. 如果结果不满意或网络策略需要恢复：

   ```powershell
   python run.py restore
   ```

## 管理员权限说明

这些命令会读取状态，通常不需要管理员：

- `check`
- `recommend`
- `bench-doh`
- `status`
- `flush`

这些命令会改系统配置，需要管理员：

- `apply`
- `restore`
- `force-doh`
- `hosts-fix`，如果通过菜单触发 hosts 修复

如果看到“此命令需要管理员权限”，请关闭当前终端，用“以管理员身份运行”重新打开 PowerShell。
