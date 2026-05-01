# Troubleshooting

> Language: [简体中文](Troubleshooting) | English

## Command Requires Administrator Privileges

These commands mutate system configuration and require elevated PowerShell:

- `apply`
- `restore`
- `force-doh`
- hosts repair actions from the interactive menu

Close the current terminal, reopen PowerShell with "Run as administrator", and rerun the command.

## Foreign DNS Resolvers All Reply Below 5 ms

This usually means UDP/53 is being intercepted, proxied, or cached locally by a router, gateway, soft router, or ISP equipment.

Recommended actions:

1. Disable forced DNS hijacking in the router.
2. Configure split DNS correctly in the router's DNS service.
3. On Windows 11, run:

   ```powershell
   python run.py force-doh
   ```

4. If the router DNS policy is intentional and trusted, leave the system unchanged.

## `force-doh` Says the System Does Not Support DoH Cmdlets

NetMedic relies on Windows native DoH configuration support, which is expected on Windows 11. Windows 10 can still run diagnostics, but system-level DoH writing may not be available.

Options:

- Use Windows 11.
- Configure DoH in the router or a local DNS proxy.
- Use `check`, `recommend`, and `bench-doh` as read-only diagnostics.

## No Active Adapter Found

Possible causes:

- No default route.
- The intended adapter is disabled.
- VPN or virtual adapters changed route priority.
- Windows networking is still initializing.

Check Windows network settings, then run:

```powershell
python run.py status
```

## Network Got Worse After Applying Changes

Rollback first:

```powershell
python run.py restore
```

Then diagnose again:

```powershell
python run.py check
python run.py recommend
```

If you use a soft router, focus on whether UDP/53 is being intercepted. If so, fix router-side policy or use `force-doh`.

## IPv6 Causes Unstable Access

Skip IPv6 DoH:

```powershell
python run.py force-doh --no-ipv6
```

This keeps the DoH setup on IPv4 addresses even if the machine appears to have IPv6.

## Show Full NRPT Rules

Summary view:

```powershell
python run.py status
```

Full list:

```powershell
python run.py status --verbose
```

## DNS Cache Makes Results Look Unchanged

Flush DNS:

```powershell
python run.py flush
```

Also restart browsers or clear browser DNS/socket caches after major DNS changes.
