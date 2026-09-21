# guard.py

[← Back to Home](Home)

A single function, `handle_packet` — the core detection pipeline, and the point where every other module is wired together.

## `handle_packet(packet, tracker, threshold, window_seconds, allowlist)`

**Arguments:**
- `packet` — a scapy packet object (a real captured packet, or in tests, one built in memory with `IP()/TCP(...)`)
- `tracker` — a `PortActivityTracker` instance; the caller ([main.py](Main)) owns one long-lived instance for the whole capture session
- `threshold` — distinct-port threshold, passed to `detector.is_scan`
- `window_seconds` — tracking window, passed to both the tracker and the detector
- `allowlist` — set of IPs to ignore, from `allowlist.load_allowlist`

**Returns:** an alert dictionary if a threat was found, or `None` otherwise.

## Pipeline

Run once per captured packet, in order:

1. `capture.extract_syn_info(packet)` — bail (return `None`) if this isn't a SYN packet at all
2. `allowlist.is_allowlisted(src_ip, allowlist)` — bail if the source is allowlisted
3. `tracker.record_hit(src_ip, dst_port, timestamp)`
4. `tracker.get_ports_in_window(src_ip, window_seconds, timestamp)`
5. `detector.is_scan(len(ports), threshold)` — bail if below threshold
6. `detector.classify_severity(len(ports), window_seconds)`
7. `alerting.build_alert(...)` — return the alert

## Role in the system

`guard.py` is a compilation of all the other modules (excluding CLI and main) into a single, sequential per-packet decision. It's the one place in the codebase, other than `main.py`, allowed to call across module boundaries — every module it calls ([capture](Capture), [allowlist](Allowlist), [tracker](Tracker), [detector](Detector), [alerting](Alerting)) is independently tested in isolation, and `handle_packet` itself is tested as an integration point, using real in-memory packets rather than a live capture.

---
[← Back to Home](Home)
