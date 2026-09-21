# PortGuard Wiki

A command-line tool that detects TCP port scanning against your device. It monitors incoming SYN packets and tracks how many distinct ports each source IP touches within a rolling time window — the more ports touched in a shorter window, the more aggressive the scan is classified as.

Some legitimate applications do check for open ports as part of normal operation — checking for port 443 to see if you're running a web server, or port 22 before attempting SSH. This kind of legitimate check typically touches only one or two ports, rarely more than 3–5, because a normal application already knows which specific service it needs and has no reason to probe broadly. A device touching many distinct ports on you in a short window has no such legitimate reason — that pattern is reconnaissance, not service discovery, and is the behavior this tool is built to catch.

## Navigation

- [Installation & Usage](Installation-and-Usage)
- **Modules:**
  - [detector.py](Detector)
  - [allowlist.py](Allowlist)
  - [alerting.py](Alerting)
  - [tracker.py](Tracker)
  - [capture.py](Capture)
  - [guard.py](Guard)
  - [cli.py](Cli)
  - [main.py](Main)
- [Detection Pipeline](Detection-Pipeline)
- [Limitations](Limitations)

## Quick Overview

PortGuard is built as eight small, independently-testable modules, each with one responsibility:

| Module | Responsibility |
|---|---|
| `detector.py` | The core "is this a scan, and how bad" decision logic |
| `allowlist.py` | Suppresses false positives from known-safe IPs |
| `alerting.py` | Builds, formats, and logs alerts |
| `tracker.py` | Tracks per-source-IP port activity over a rolling time window |
| `capture.py` | Recognises SYN packets and listens for live traffic |
| `guard.py` | Wires the above together into a single per-packet pipeline |
| `cli.py` | Command-line argument definitions |
| `main.py` | Orchestrates everything and starts the live capture |

See [Detection Pipeline](Detection-Pipeline) for how a single packet flows through all of these in sequence.
