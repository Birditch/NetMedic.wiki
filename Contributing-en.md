# Contributing

> Language: [简体中文](Contributing) | English

Contributions are welcome for bug reports, DNS providers, translations, platform backends, diagnostics, and documentation.

## Good Bug Reports

Please include:

- Output of `python run.py status`
- Output of `python run.py check`, with public IPv4 redacted if needed
- Windows version, ideally from `winver`
- Whether the machine is behind a soft router, policy router, VPN, or transparent proxy
- The exact command that triggered the issue
- Whether PowerShell was elevated when running mutating commands

## Local Development

```powershell
git clone https://github.com/Birditch/NetMedic.git
cd NetMedic
pip install -r requirements.txt
python run.py status
```

Before opening a PR, run:

```powershell
python -m compileall netmedic
```

If development dependencies are installed, run pyflakes as well.

## Code Style

- Python 3.10 or newer.
- 4-space indentation.
- Type hints are encouraged.
- Keep each PR focused on one feature or fix.
- Avoid unrelated formatting churn.
- Keep platform-specific code behind platform adapters where practical.

## Adding a DNS Provider

The bundled catalog should contain uncensored and unfiltered resolvers only. Do not add providers that block ads, adult content, malware, political domains, or other content categories to the default list.

Files to edit:

- `netmedic/data/public_dns.py`
- `netmedic/fix/doh.py` for `DOH_PROVIDERS`

Each DoH provider entry needs:

- `url`
- `region`
- `operator`
- `notes`
- `v4_ips`
- optional `v6_ips`

## Adding a Language

1. Copy `netmedic/locales/en.json` to `netmedic/locales/<lang-code>.json`.
2. Translate values only. Do not translate keys.
3. Add the language code to `SUPPORTED` in `netmedic/i18n.py`.
4. Update the README language list.
5. Open a PR.

Use IETF language codes such as `de`, `fr`, or `pt-BR`.

## Platform Backends

Windows is the current full repair runtime. macOS and Linux have package/runtime preview support, with DNS-mutating backend work tracked in the roadmap.

When adding a backend, keep the `PlatformAdapter` contract stable and avoid leaking platform-specific behavior into the CLI layer.

## Release Flow

Maintainers typically:

1. Bump version metadata in `netmedic/__init__.py`.
2. Update `CHANGELOG.md`.
3. Tag `vMAJOR.MINOR.PATCH`.
4. Publish wheel and source distribution.
