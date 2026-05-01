# Getting Started

> Language: [简体中文](Getting-Started) | English

This page gives first-time users the shortest practical path through NetMedic.

## Requirements

| Item | Requirement |
|---|---|
| Operating system | Windows 10 / 11 |
| Python | 3.10 or newer |
| Shell | PowerShell recommended |
| Privileges | Diagnostics do not need admin; system DNS, NRPT, hosts, and restore operations do |

macOS and Linux currently have pure-Python package/runtime preview support. DNS-mutating backends are in progress.

## Run from Source

```powershell
git clone https://github.com/Birditch/NetMedic.git
cd NetMedic
python run.py
```

On first run, NetMedic will:

1. Check whether `dnspython`, `rich`, `typer`, `httpx`, and `h2` can be imported.
2. Prompt to install missing dependencies.
3. Ask for UI language.
4. Ask for country/region.
5. Open the interactive menu.

## Interactive Mode

```powershell
python run.py
```

The launcher shows a numbered menu. Each item includes a localized summary and indicates whether administrator privileges are required.

## Direct CLI Mode

Every major menu action also has a direct command:

```powershell
python run.py status
python run.py check
python run.py recommend
python run.py bench-doh
python run.py force-doh
python run.py restore
```

After package installation, the same commands are available through:

```bash
netmedic status
nm status
```

`netmedic` and `nm` are exact aliases.

## Recommended First Diagnostic Flow

Start without administrator privileges:

```powershell
python run.py check
```

Ask NetMedic for a recommendation without changing the system:

```powershell
python run.py recommend
```

If UDP/53 interception is likely and you are on Windows 11, open PowerShell as Administrator:

```powershell
python run.py force-doh
```

Verify the current state:

```powershell
python run.py status
```

Rollback if needed:

```powershell
python run.py restore
```

## Administrator Privileges

Usually read-only:

- `check`
- `recommend`
- `bench-doh`
- `status`
- `flush`

Mutates system state:

- `apply`
- `restore`
- `force-doh`
- hosts repair actions from the menu

If NetMedic reports that a command needs administrator privileges, close the terminal and reopen PowerShell with "Run as administrator".
