# Detection Pipeline

[← Back to Home](Home)

How a single packet flows through the system, start to finish.

```
Live network traffic
        │
        ▼
  capture.py: start_capture()  ──▶  scapy sniff() on every interface
        │
        │ (every packet, TCP-filtered)
        ▼
  main.py: on_packet(packet)
        │
        ▼
  guard.py: handle_packet(packet, tracker, threshold, window, allowlist)
        │
        ├─ 1. capture.extract_syn_info(packet)
        │      └─ not a SYN? → return None (pipeline ends here)
        │
        ├─ 2. allowlist.is_allowlisted(src_ip, allowlist)
        │      └─ allowlisted? → return None (pipeline ends here)
        │
        ├─ 3. tracker.record_hit(src_ip, dst_port, timestamp)
        │
        ├─ 4. tracker.get_ports_in_window(src_ip, window, timestamp)
        │      └─ returns: set of distinct ports hit recently
        │
        ├─ 5. detector.is_scan(len(ports), threshold)
        │      └─ below threshold? → return None (pipeline ends here)
        │
        ├─ 6. detector.classify_severity(len(ports), window)
        │      └─ returns: "aggressive" | "moderate" | "slow"
        │
        └─ 7. alerting.build_alert(src_ip, ports, severity, window)
               └─ returns: alert dict
        │
        ▼
  main.py: on_packet continues
        │
        ├─ alerting.format_alert_text(alert)  → printed to terminal
        │
        ├─ if --log set: alerting.log_alert_json(alert, path)
        │
        └─ every N packets (not every packet):
               tracker.prune(now=time.time(), max_age_seconds=window)
               └─ discards hits older than the tracking window,
                  keeping memory bounded over a long-running capture
```

## Why pruning happens here, not in guard.py

`tracker.prune()` is deliberately **not** a step in `handle_packet`'s per-packet pipeline above. Two reasons:

1. **Scope** — `handle_packet` processes one packet and makes one decision (scan or not). Pruning is unrelated to any single packet's outcome; it's housekeeping for the tracker's memory over *time*, not a decision that affects whether the current packet triggers an alert.
2. **Cost** — pruning sweeps every tracked source IP's hit history. Running that on *every* packet (`handle_packet` is called once per SYN seen) would mean full-tracker sweeps at packet-arrival frequency — wasteful, since old data doesn't meaningfully accumulate between two packets a few milliseconds apart. `main.py` instead calls it periodically (e.g. every 100 packets processed), which is why `main.py` — not `guard.py` — is the only place that understands the capture as an ongoing process rather than a sequence of isolated events. See [main.py](Main) and [tracker.py](Tracker).

Every module in this chain (`capture`, `allowlist`, `tracker`, `detector`, `alerting`) is independently unit-testable, using data constructed in memory — no live network needed for any of them. `guard.py`'s `handle_packet` is the one function that calls across all of them, and is tested as a genuine integration point using real in-memory scapy packets. Only `capture.py`'s `start_capture` is excluded from automated testing, since it requires a live interface and elevated privileges — see [capture.py](Capture) and [Limitations](Limitations).

---
[← Back to Home](Home)