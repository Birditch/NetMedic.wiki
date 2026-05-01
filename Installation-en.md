# Installation

> Language: [简体中文](Installation) | English

NetMedic is distributed as a pure Python package. There are no compiled native extensions or per-architecture binary blobs.

## Method 1: Run from Source

Best for development and immediate testing:

```powershell
git clone https://github.com/Birditch/NetMedic.git
cd NetMedic
pip install -r requirements.txt
python run.py
```

You can also run:

```powershell
python run.py
```

If dependencies are missing, the launcher will prompt for installation.

## Method 2: pip

Once a stable release is available on PyPI:

```bash
pip install netmedic
```

Preview releases:

```bash
pip install --pre netmedic
```

Installed commands:

```bash
netmedic
nm
netmedic check
nm --lang ja status
```

## Method 3: GitHub Release Wheel

Release pages can attach a wheel and source distribution:

```bash
pip install https://github.com/Birditch/NetMedic/releases/download/v1.0.1-beta.1/netmedic-1.0.1b1-py3-none-any.whl
```

The wheel is pure Python and is intended to work across CPU architectures where Python 3.10+ is available.

## Method 4: pipx

Use `pipx` when you do not want NetMedic dependencies in a global environment:

```bash
pipx install netmedic
```

## Method 5: Homebrew

A tap-ready formula exists in the repository:

```bash
brew tap birditch/netmedic https://github.com/Birditch/NetMedic
brew install netmedic
```

The current macOS DNS-mutating backend is not complete, so this path is mainly for package distribution, runtime preview, and future cross-platform work.

## Planned Package Managers

Tracked in the roadmap:

- apt
- Snap
- winget
- Chocolatey
- Scoop

The main blocker is publishing a stable `1.0.1` release.

## Verify Installation

Package install:

```bash
netmedic --help
netmedic status
```

Source checkout:

```powershell
python run.py --help
python run.py status
```

If `status` cannot find an active adapter, verify that the machine has a default route and that VPN or virtual adapters are not hiding the intended interface.
