# allowlist.py

[← Back to Home](Home)

Two functions, used to suppress false positives.

## `load_allowlist(filepath)`

Loads a newline-separated file of IP addresses into a set.

**Arguments:**
- `filepath` — path to the file containing IPs considered not a threat to the system

**Returns:** a set of IP address strings.

## `is_allowlisted(ip, allowlist)`

Checks whether `ip` is present in `allowlist`.

**Arguments:**
- `ip` — the address being checked
- `allowlist` — the set of addresses known to be safe

**Returns:** `True` if `ip` is in `allowlist`, otherwise `False`.

## Role in the system

`allowlist.py` acts as a filter: it prevents the system from flagging non-malicious scans (e.g. your own monitoring tools) as threats, and also allows a more aggressive (tighter) threshold to be used elsewhere, since known-safe IPs can be explicitly excluded rather than relied upon to stay under a looser threshold. It's consulted early in the [detection pipeline](Detection-Pipeline), before any tracking or scoring happens for a given source IP.

---
[← Back to Home](Home)
