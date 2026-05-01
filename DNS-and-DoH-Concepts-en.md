# DNS and DoH Concepts

> Language: [简体中文](DNS-and-DoH-Concepts) | English

This page explains why NetMedic measures UDP DNS speed, pollution, DoH behavior, and NRPT split rules.

## UDP/53 DNS Pollution

Traditional DNS commonly uses UDP port 53. If a middlebox or upstream network races a forged response ahead of the real resolver, the operating system may accept the wrong IP.

Common symptoms:

- A foreign site resolves to an obviously wrong or unreachable IP.
- Latency is impossibly low for a physically distant resolver.
- Repeating the same lookup gives inconsistent answers.
- Browser refreshes appear to "fix" the issue temporarily.

NetMedic uses known poison IPs and suspicious latency signals to identify this class of problem.

## Soft-Router DNS Hijacking

Many soft routers, policy routers, captive portals, or home gateways force all UDP/53 traffic through a local resolver. In that case, changing Windows DNS may not change where DNS traffic really goes.

NetMedic treats a large number of foreign resolvers replying below 5 ms as suspicious. From many networks, that result is physically implausible and usually means local interception, forced caching, or DNS proxying.

Possible fixes:

- Disable forced DNS hijacking in the router.
- Configure split DNS correctly in the router's DNS service.
- Use Windows 11 native DoH so DNS traffic goes over HTTPS:443.
- Do nothing if you intentionally trust the router's DNS policy.

## DoH

DoH means DNS over HTTPS. Queries are sent through HTTPS, typically on port 443.

Benefits:

- Bypasses simple UDP/53 interception.
- Allows direct measurement of real encrypted DNS providers.
- Can be configured through Windows 11 native DoH support.

`force-doh` does this:

1. Checks whether the system supports the required DoH cmdlets.
2. Benchmarks candidate DoH providers over HTTPS.
3. Filters polluted, timed out, or suspicious results.
4. Shows the clean Top 5 providers.
5. Registers DoH templates.
6. Sets adapter DNS and optionally writes NRPT split rules.

## NRPT

NRPT stands for Name Resolution Policy Table. It is a Windows mechanism for resolving specific namespaces through specific DNS servers.

NetMedic uses NRPT to split DNS:

- Domestic or region-sensitive namespaces use domestic DNS.
- Everything else uses the primary DoH provider.

This helps avoid domestic services resolving to foreign edge IPs and reduces region-mismatch failures.

## Scope

`force-doh --scope` controls the candidate set:

| Scope | Meaning |
|---|---|
| `country` | Test only the current country/region candidates |
| `country+majors` | Test current country/region candidates plus global major providers |
| `all` | Test every bundled provider |

The default `country+majors` is a good starting point for most users.

## IPv6

NetMedic tests IPv6 reachability before registering IPv6 DoH IPs. If your network advertises IPv6 but does not route it reliably, use:

```powershell
python run.py force-doh --no-ipv6
```
