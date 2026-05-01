# Commands

> Language: [简体中文](Commands) | English

NetMedic has two entry styles:

- Interactive launcher: `python run.py`
- Direct CLI: `python run.py <command>`

After installation, `netmedic` and `nm` are equivalent:

```bash
netmedic check
nm check
```

## Global Option

```powershell
python run.py --lang zh-CN status
python run.py --lang ja check
```

`--lang` overrides the UI language for the current run.

## Diagnostic Commands

| Command | Admin required | Purpose |
|---|---:|---|
| `check` | No | Full checkup: adapter, connectivity, DNS speed, pollution, MTU |
| `recommend` | No | Recommend DNS strategy without changing the system |
| `bench-doh` | No | Run DoH speed and pollution benchmark only |
| `status` | No | Show active adapter and NRPT rules |

Examples:

```powershell
python run.py check
python run.py check --skip-speed
python run.py check --skip-pollution
python run.py recommend
python run.py bench-doh
python run.py status
python run.py status --verbose
```

## Mutating Commands

| Command | Admin required | Purpose |
|---|---:|---|
| `apply` | Yes | Apply normal DNS and optional NRPT split rules |
| `force-doh` | Yes | Benchmark, select, register, and apply Windows native DoH |
| `restore` | Yes | Restore DNS from the latest backup and remove NetMedic NRPT rules |
| `flush` | Usually no | Flush DNS cache |

Examples:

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

## `force-doh` Options

| Option | Meaning |
|---|---|
| `--scope country` | Test only country/region-specific candidates |
| `--scope country+majors` | Test country/region candidates plus global majors |
| `--scope all` | Test every bundled provider |
| `--intl-dns` | Manually set primary DoH IPs, comma-separated |
| `--cn-dns` | Manually set domestic split DoH IPs, comma-separated |
| `--no-nrpt` | Do not write NRPT split rules |
| `--no-ipv6` | Skip IPv6 DoH IPs even when IPv6 works |

## Recommended Order

Diagnose:

```powershell
python run.py check
python run.py recommend
```

Apply DoH when appropriate:

```powershell
python run.py force-doh
```

Verify:

```powershell
python run.py status
```

Rollback:

```powershell
python run.py restore
```
