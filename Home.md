# NetMedic Wiki

NetMedic is a DNS and network connectivity doctor focused on Windows today, with packaging and adapter work in place for future macOS and Linux support.

NetMedic 是一个 DNS 与网络连通性诊断/修复工具，目前以 Windows 为主要运行平台，并为未来 macOS / Linux 后端预留了包分发和平台抽象。

## Language

- [[简体中文 Wiki|Home-zh-CN]]
- [[English Wiki|Home-en]]

## Project

| Item | Value |
|---|---|
| Repository | [Birditch/NetMedic](https://github.com/Birditch/NetMedic) |
| Current package version | `1.0.1b1` |
| Display version | `1.0.1 preview beta1` |
| License | MIT |
| Main runtime target | Windows 10 / 11 |

## Quick Start

```powershell
git clone https://github.com/Birditch/NetMedic.git
cd NetMedic
python run.py
```

`python run.py` opens the interactive launcher. Direct CLI commands are also available:

```powershell
python run.py check
python run.py recommend
python run.py force-doh
python run.py status
python run.py restore
```

## About the Wiki Tab

The repository is public, but GitHub Wiki is still controlled by a separate repository setting. The repository previously had:

```json
{
  "visibility": "public",
  "has_wiki": false
}
```

That meant the Wiki feature was disabled in repository settings. It has now been enabled.
