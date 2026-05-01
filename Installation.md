# 安装指南

> Language: 简体中文 | [English](Installation-en)

NetMedic 是纯 Python 包，没有绑定特定 CPU 架构的二进制组件。只要系统有 Python 3.10 以上版本，就可以安装或从源码运行。

## 方法一：从源码运行

这是当前最直接、最适合开发和验证的方式：

```powershell
git clone https://github.com/Birditch/NetMedic.git
cd NetMedic
pip install -r requirements.txt
python run.py
```

也可以只运行：

```powershell
python run.py
```

如果缺依赖，启动器会提示安装。

## 方法二：pip 安装

发布到 PyPI 后：

```bash
pip install netmedic
```

预览版：

```bash
pip install --pre netmedic
```

安装后可用：

```bash
netmedic
nm
netmedic check
nm --lang ja status
```

## 方法三：从 GitHub Release 安装 wheel

发布页面附带 wheel 后，可以直接安装：

```bash
pip install https://github.com/Birditch/NetMedic/releases/download/v1.0.1-beta.1/netmedic-1.0.1b1-py3-none-any.whl
```

wheel 是纯 Python wheel，适合 Windows x64 / x86 / ARM64，也适合 macOS / Linux 的预览运行时和后续后端。

## 方法四：pipx

如果不想把依赖放进全局 site-packages：

```bash
pipx install netmedic
```

## 方法五：Homebrew

仓库里已经有 tap-ready formula：

```bash
brew tap birditch/netmedic https://github.com/Birditch/NetMedic
brew install netmedic
```

当前 macOS DNS 写入后端仍在推进中，所以 Homebrew 路径主要面向包分发、预览运行时和后续跨平台开发。

## 计划中的包管理器

这些渠道在 [[路线图|Roadmap]] 中跟踪：

- apt
- Snap
- winget
- Chocolatey
- Scoop

主要前置条件是发布 `1.0.1` 稳定版。

## 安装后检查

```bash
netmedic --help
netmedic status
```

如果是源码运行：

```powershell
python run.py --help
python run.py status
```
