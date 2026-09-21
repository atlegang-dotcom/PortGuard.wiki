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
        └─ if --log set: alerting.log_alert_json(alert, path)
```

## Why it's structured this way

Every module in this chain (`capture`, `allowlist`, `tracker`, `detector`, `alerting`) is independently unit-testable, using data constructed in memory — no live network needed for any of them. `guard.py`'s `handle_packet` is the one function that calls across all of them, and is tested as a genuine integration point using real in-memory scapy packets. Only `capture.py`'s `start_capture` is excluded from automated testing, since it requires a live interface and elevated privileges — see [capture.py](Capture) and [Limitations](Limitations).

---
[← Back to Home](Home)
