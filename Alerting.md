# alerting.py

[← Back to Home](Home)

Three functions, responsible for building, formatting, and logging alerts — never for detection logic itself.

## `build_alert(src_ip, ports, severity, window_seconds)`

Assembles a structured alert dictionary from a detected scan.

**Arguments:**
- `src_ip` — the address that carried out the scan
- `ports` — the set of ports it hit
- `severity` — `"aggressive"`, `"moderate"`, or `"slow"`, from `detector.classify_severity`
- `window_seconds` — the time window used for detection

**Returns:** a dict with `src_ip`, `port_count`, `ports` (sorted), `severity`, and `window_seconds`.

## `format_alert_text(alert)`

Renders an alert dictionary as a human-readable, one-line string suitable for printing to the terminal in real time.

**Arguments:**
- `alert` — the dictionary produced by `build_alert`

**Returns:** a formatted string.

## `log_alert_json(alert, filepath)`

Appends an alert to a JSON-lines log file (one JSON object per line).

**Arguments:**
- `alert` — the alert dictionary
- `filepath` — the file to append to

## Role in the system

Saving alerts to a log file is optional, controlled via command-line arguments (`--log`). Printing to the terminal always happens when a scan is detected; logging to disk only happens if a log path is provided. This module has no say in *whether* something is a threat — it only formats and records decisions already made upstream in [detector.py](Detector) and [guard.py](Guard).

---
[← Back to Home](Home)
