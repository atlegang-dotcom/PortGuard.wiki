# detector.py

[← Back to Home](Home)

The core detection logic — two functions, both pure (no side effects, no state).

## `is_scan(port_count, threshold)`

Decides whether a distinct-port count within a time window counts as a scan.

**Arguments:**
- `port_count` — number of distinct ports scanned within the tracking window
- `threshold` — the minimum distinct-port count that counts as scanning behaviour

**Returns:** `True` if `port_count >= threshold`, otherwise `False`.

The threshold is set by the user depending on what they consider a potential threat. A normal service would typically use no more than 3–5 ports on a device — most legitimate applications touch far fewer, since they already know which specific service they need and have no reason to probe broadly. That said, some legitimate multi-service applications (e.g. a web server that also handles SSH-based messaging and FTP-based media storage) could reasonably use several ports at once — the threshold is left tunable rather than hardcoded, to account for this.

## `classify_severity(port_count, window_seconds)`

Classifies how aggressive a detected scan is, based on **ports-per-second** — the ratio of ports touched to time taken, not either figure alone.

**Arguments:**
- `port_count` — distinct ports scanned within the window
- `window_seconds` — the amount of time it took to scan them

**Returns:** one of `"aggressive"`, `"moderate"`, `"slow"`, based on `port_count / window_seconds`:

| Severity | Rate (ports/sec) |
|---|---|
| aggressive | high — many ports scanned in a short space of time |
| moderate | medium |
| slow | low — ports scanned over a comparatively long period |

The time taken for a scan does not rule out malicious intent — a slow scan simply reflects a more careful attacker. Note that a sufficiently slow scan (spread beyond the configured tracking window) may not be classified as a scan at all, since detection only evaluates activity within the rolling window — see [Limitations](Limitations).

## Role in the system

`detector.py` is the decision-making module: given a threshold and the number of ports hit, it determines whether a threat exists, and how urgent that threat is based on how quickly the ports were hit. It has no knowledge of packets, capture, or IPs — it operates purely on numbers handed to it by [guard.py](Guard).

---
[← Back to Home](Home)
