# Configuration and State

> Language: [简体中文](Configuration-and-State) | English

NetMedic stores user choices, DNS backups, and future logs outside the package directory.

## State Directory

`1.0.1b1` uses a cross-platform user state directory:

| Path | Purpose |
|---|---|
| `~/.netmedic/config.json` | Language, country/region, scope, IPv6 preference |
| `~/.netmedic/backups/` | DNS snapshots taken before mutating commands |
| `~/.netmedic/logs/` | Reserved for future structured logs |

Override the state root:

```powershell
$env:NETMEDIC_HOME = "D:\NetMedicState"
netmedic status
```

Older source checkouts may contain:

| Path | Purpose |
|---|---|
| `.netmedic_config.json` | Older local config |
| `backups/` | Older backup directory |

## Backup Behavior

`apply` and `force-doh` snapshot current DNS state before changing the adapter. The latest backup is used by:

```powershell
python run.py restore
```

`restore` will:

1. Read the latest backup.
2. Restore adapter DNS.
3. Remove NRPT rules written by NetMedic.
4. Flush DNS cache.

## Language Selection

Language priority:

1. CLI `--lang`
2. Saved config
3. `NETMEDIC_LANG`
4. Operating system locale
5. `en` fallback

Examples:

```powershell
python run.py --lang zh-CN check
python run.py --lang en status
python run.py --lang ja bench-doh
```

## Country/Region and Scope

Country/region affects DoH candidate filtering. Scope controls how wide the candidate set is:

- `country`
- `country+majors`
- `all`

Override directly:

```powershell
python run.py force-doh --scope all
```

## Privacy

NetMedic does not upload speed tests, pollution checks, DNS configuration, or adapter data by default.

Any future public dataset submission should be:

- Explicit opt-in.
- Clearly shown before submission.
- Safe to skip without reducing local functionality.
