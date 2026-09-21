# tracker.py

[← Back to Home](Home)

A single class, `PortActivityTracker`, responsible for recording and maintaining the port-hit history that detection is based on. This is the only stateful module in the system — everything else is pure functions.

Time is always passed in explicitly (`now`, `timestamp`) rather than read internally, which is what makes this class testable without real sleeps or timing races.

## `record_hit(self, src_ip, port, timestamp)`

Records that `src_ip` sent a SYN to `port` at `timestamp`.

## `get_ports_in_window(self, src_ip, window_seconds, now)`

Returns the set of distinct ports `src_ip` has hit within the last `window_seconds`, relative to `now`.

**Returns:** a set of port numbers. Empty set if `src_ip` is unknown or has no recent hits.

## `prune(self, now, max_age_seconds)`

Housekeeping: discards hits older than `max_age_seconds` so memory doesn't grow unbounded during a long-running capture. If an IP has no remaining hits after pruning, it's removed from internal state entirely.

Called periodically during a live capture (not on every packet) to keep memory usage stable over time — see [main.py](Main) for how this is scheduled.

## Role in the system

`tracker.py` is the memory of the system: it's what allows PortGuard to answer "how many *different* ports has this IP touched *recently*," which is the entire basis for scan detection. Without it, every packet would be evaluated in isolation, with no concept of a pattern building up over time.

---
[← Back to Home](Home)
