# FAQ

> Language: [简体中文](FAQ) | English

## Why did a public repository not show a Wiki tab?

Public repositories can use Wiki, but the feature can be disabled in repository settings. This repository previously had:

```json
{
  "visibility": "public",
  "has_wiki": false
}
```

So the cause was not repository visibility. The Wiki feature was disabled.

Enable path:

`Settings` -> `Features` -> `Wikis`

CLI/API equivalent:

```bash
gh api -X PATCH repos/Birditch/NetMedic -f has_wiki=true
```

## Does NetMedic change DNS automatically?

No. Diagnostic commands only read and measure.

Commands that mutate system state are explicit:

- `apply`
- `force-doh`
- `restore`

They require administrator privileges.

## Is there a backup before changes?

Yes. `apply` and `force-doh` back up current DNS state first.

Rollback:

```powershell
python run.py restore
```

## Can Windows 10 use NetMedic?

Windows 10 can run diagnostics and some helper commands. Native system DoH setup depends on Windows 11 support, so `force-doh` may not be available on Windows 10.

## Can macOS or Linux use NetMedic?

Yes. The package and code structure support a cross-platform direction, and macOS/Linux have pure-Python package/runtime preview support. DNS-mutating backends are not complete yet, so those platforms are currently best for installation testing, development, and backend contributions.

## Why not do all split DNS on the router?

If you trust and control the router DNS policy, router-side split DNS is a valid design.

NetMedic is useful when:

- You need to confirm whether the problem is DNS pollution, interception, or region mismatch.
- You want a reversible Windows-side DoH/NRPT repair path.
- You cannot or do not want to change router configuration.

## Why are foreign DNS replies below 5 ms suspicious?

For physically distant foreign resolvers, stable sub-5 ms replies are usually implausible. If many foreign resolvers show that result, a local router, gateway, or DNS proxy is probably intercepting or caching UDP/53.

## What is the difference between `force-doh` and `apply`?

`apply` writes normal DNS and optional NRPT split rules.

`force-doh` registers Windows DoH templates and makes DNS queries use HTTPS:443, which is better when UDP/53 is intercepted.

## How do I benchmark without changing the system?

```powershell
python run.py check
python run.py recommend
python run.py bench-doh
```

## How do I inspect current NRPT rules?

Summary:

```powershell
python run.py status
```

Full list:

```powershell
python run.py status --verbose
```
